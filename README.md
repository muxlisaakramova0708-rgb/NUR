# NUR_AI
import 'dart:async';
import 'dart:convert';
import 'dart:io';
import 'dart:typed_data';
import 'package:flutter/material.dart';
import 'package:flutter/semantics.dart';
import 'package:camera/camera.dart';
import 'package:google_mlkit_text_recognition/google_mlkit_text_recognition.dart';
import 'package:google_generative_ai/google_generative_ai.dart';
import 'package:flutter_tts/flutter_tts.dart';
import 'package:hive_flutter/hive_flutter.dart';
import 'package:audioplayers/audioplayers.dart';
import 'package:http/http.dart' as http;

late List<CameraDescription> cameras;

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Katta xotira bazasi (Hive)
  await Hive.initFlutter();
  await Hive.openBox('nur_memory_box');

  // Kameralarni olish
  cameras = await availableCameras();

  runApp(const NurVoiceAssistantApp());
}

class NurVoiceAssistantApp extends StatelessWidget {
  const NurVoiceAssistantApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'NUR AI — Mohira AI bilan',
      debugShowCheckedModeBanner: false,
      theme: ThemeData.dark().copyWith(
        scaffoldBackgroundColor: Colors.black,
        primaryColor: Colors.amber,
      ),
      home: const NurMainScreen(),
    );
  }
}

class NurMainScreen extends StatefulWidget {
  const NurMainScreen({super.key});

  @override
  State<NurMainScreen> createState() => _NurMainScreenState();
}

class _NurMainScreenState extends State<NurMainScreen> {
  CameraController? _cameraController;
  final TextRecognizer _textRecognizer = TextRecognizer();
  final FlutterTts _flutterTts = FlutterTts();
  final AudioPlayer _audioPlayer = AudioPlayer();
  final Box _memoryBox = Hive.box('nur_memory_box');

  late final GenerativeModel _aiModel;
  late ChatSession _chatSession;

  // API kalitlari
  static const String _geminiApiKey = String.fromEnvironment(
    'GEMINI_API_KEY',
    defaultValue: 'SIZNING_GEMINI_API_KALITINGIZ',
  );
  static const String _mohiraApiKey = String.fromEnvironment(
    'MOHIRA_API_KEY',
    defaultValue: 'SIZNING_MOHIRA_AI_API_KALITINGIZ',
  );

  // Mohira AI TTS endpoint (kabinetingizdagi rasmiy URL bilan tekshiring)
  static const String _mohiraTtsUrl = 'https://api.mohira.ai/v1/tts';

  bool _isProcessingFrame = false;
  bool _isDocumentAligned = false;
  bool _isAnalyzingDocument = false;
  int _alignedFramesCount = 0;
  String _statusText = "NUR tayyor. Hujjatni kameraga tuting.";

  @override
  void initState() {
    super.initState();
    _initAIAndMemory();
    _initTTS();
    _initCamera();
  }

  // --- 1. GEMINI AI VA KATTA XOTIRA ---
  void _initAIAndMemory() {
    _aiModel = GenerativeModel(
      model: 'gemini-2.5-flash',
      apiKey: _geminiApiKey,
      systemInstruction: Content.system(
        "Sening isming NUR. Sen ko'zi ojiz va zaif ko'ruvchi foydalanuvchilarga yordam beruvchi "
        "intellektual ovozli yordamchisan. Faqat sof, adabiy, ravon va aksentsiz o'zbek tilida javob ber. "
        "Hujjat yuborilganda: 1) Hujjat turini ayt; 2) Eng muhim ma'lumotlarni (sana, raqam, ism, xulosa) "
        "aniq o'qib ber; 3) Oxirida qo'shimcha savol bor-yo'qligini so'ra.",
      ),
    );

    final List<Content> history = [];
    final List<dynamic> savedHistory = _memoryBox.get('chat_history', defaultValue: []);
    for (final item in savedHistory) {
      history.add(Content.text(item.toString()));
    }

    _chatSession = _aiModel.startChat(history: history);
  }

  // --- 2. TALKBACK + MOHIRA AI AKSENTSIZ OVOZ ---
  Future<void> _initTTS() async {
    await _flutterTts.setLanguage("uz-UZ");
    await _flutterTts.setSpeechRate(0.5);
    await _flutterTts.setPitch(1.0);
    await _speakAndAnnounce(_statusText);
  }

  Future<void> _speakAndAnnounce(String text) async {
    if (!mounted) return;
    setState(() => _statusText = text);

    // TalkBack ekran o'quvchiga matn yangilanganini darhol yetkazadi
    SemanticsService.announce(text, TextDirection.ltr);

    // Avval Mohira AI orqali aksentsiz o'zbekcha audio olishga harakat qilamiz
    final bool playedFromMohira = await _playMohiraTts(text);

    // Agar internet/API vaqtincha javob bermasa, zaxira tizim TTS ishlaydi
    if (!playedFromMohira) {
      await _flutterTts.speak(text);
    }
  }

  Future<bool> _playMohiraTts(String text) async {
    if (_mohiraApiKey.isEmpty || _mohiraApiKey == 'SIZNING_MOHIRA_AI_API_KALITINGIZ') {
      return false;
    }

    try {
      final response = await http
          .post(
            Uri.parse(_mohiraTtsUrl),
            headers: {
              'Authorization': 'Bearer $_mohiraApiKey',
              'Content-Type': 'application/json',
              'Accept': 'audio/mpeg, application/json',
            },
            body: jsonEncode({
              'text': text,
              'language': 'uz',
              'format': 'mp3',
            }),
          )
          .timeout(const Duration(seconds: 12));

      if (response.statusCode != 200) {
        debugPrint('Mohira AI TTS status: ${response.statusCode}');
        return false;
      }

      final contentType = response.headers['content-type'] ?? '';

      // 1-holat: API to'g'ridan-to'g'ri MP3/WAV baytlarini qaytarsa
      if (contentType.contains('audio')) {
        await _audioPlayer.stop();
        await _audioPlayer.play(BytesSource(response.bodyBytes));
        return true;
      }

      // 2-holat: API JSON ichida audio_url yoki base64 audio qaytarsa
      final decoded = jsonDecode(response.body);
      if (decoded is Map<String, dynamic>) {
        if (decoded['audio_url'] is String) {
          await _audioPlayer.stop();
          await _audioPlayer.play(UrlSource(decoded['audio_url'] as String));
          return true;
        }
        if (decoded['audio_base64'] is String) {
          final Uint8List bytes = base64Decode(decoded['audio_base64'] as String);
          await _audioPlayer.stop();
          await _audioPlayer.play(BytesSource(bytes));
          return true;
        }
      }

      return false;
    } catch (e) {
      debugPrint('Mohira AI TTS xatosi: $e');
      return false;
    }
  }

  // --- 3. KAMERA VA HUJJAT TO'G'RI JOYLASHUVI ---
  Future<void> _initCamera() async {
    if (cameras.isEmpty) return;

    _cameraController = CameraController(
      cameras.first,
      ResolutionPreset.high,
      enableAudio: false,
      imageFormatGroup: Platform.isAndroid ? ImageFormatGroup.nv21 : ImageFormatGroup.bgra8888,
    );

    await _cameraController!.initialize();
    if (!mounted) return;
    setState(() {});

    _cameraController!.startImageStream((CameraImage image) {
      if (_isProcessingFrame || _isAnalyzingDocument) return;
      _checkDocumentAlignment(image);
    });
  }

  Future<void> _checkDocumentAlignment(CameraImage image) async {
    _isProcessingFrame = true;
    try {
      final inputImage = _convertCameraImage(image);
      if (inputImage == null) return;

      final RecognizedText recognizedText = await _textRecognizer.processImage(inputImage);

      if (recognizedText.blocks.length >= 4) {
        _alignedFramesCount++;

        if (!_isDocumentAligned && _alignedFramesCount == 1) {
          await _playReadySignal();
          await _speakAndAnnounce("Hujjat to'g'ri ko'rindi, qimirlatmang.");
          _isDocumentAligned = true;
        }

        if (_alignedFramesCount >= 3) {
          _alignedFramesCount = 0;
          await _captureAndAnalyzeDocument();
        }
      } else {
        _alignedFramesCount = 0;
        _isDocumentAligned = false;
      }
    } catch (e) {
      debugPrint("Kadrni tekshirishda xato: $e");
    } finally {
      await Future.delayed(const Duration(milliseconds: 600));
      _isProcessingFrame = false;
    }
  }

  Future<void> _playReadySignal() async {
    try {
      await _audioPlayer.play(AssetSource('sounds/ready_beep.mp3'));
    } catch (_) {}
  }

  // --- 4. SURATGA OLISH, TAHLIL VA KATTA XOTIRA ---
  Future<void> _captureAndAnalyzeDocument() async {
    if (_cameraController == null || _isAnalyzingDocument) return;

    setState(() => _isAnalyzingDocument = true);
    await _cameraController!.stopImageStream();
    await _speakAndAnnounce("Suratga olindi. Hujjat tahlil qilinmoqda.");

    try {
      final XFile photo = await _cameraController!.takePicture();
      final Uint8List imageBytes = await photo.readAsBytes();

      final response = await _chatSession.sendMessage(
        Content.multi([
          TextPart("Ushbu hujjatni o'qi, asosiy mazmunini tahlil qil va o'zbek tilida tushuntir."),
          DataPart('image/jpeg', imageBytes),
        ]),
      );

      final String resultText = response.text ?? "Hujjat matnini aniqlab bo'lmadi.";
      _saveToLongTermMemory(resultText);
      await _speakAndAnnounce(resultText);
    } catch (e) {
      await _speakAndAnnounce("Tahlil vaqtida xatolik yuz berdi. Internetni tekshiring.");
    } finally {
      if (mounted) {
        setState(() {
          _isAnalyzingDocument = false;
          _isDocumentAligned = false;
        });
      }
    }
  }

  void _saveToLongTermMemory(String text) {
    final List<dynamic> history = _memoryBox.get('chat_history', defaultValue: []);
    history.add("[${DateTime.now().toIso8601String()}] $text");
    _memoryBox.put('chat_history', history);
  }

  InputImage? _convertCameraImage(CameraImage image) {
    final WriteBuffer allBytes = WriteBuffer();
    for (final Plane plane in image.planes) {
      allBytes.putUint8List(plane.bytes);
    }
    return InputImage.fromBytes(
      bytes: allBytes.done().buffer.asUint8List(),
      metadata: InputImageMetadata(
        size: Size(image.width.toDouble(), image.height.toDouble()),
        rotation: InputImageRotation.rotation90deg,
        format: InputImageFormat.nv21,
        bytesPerRow: image.planes[0].bytesPerRow,
      ),
    );
  }

  @override
  void dispose() {
    _cameraController?.dispose();
    _textRecognizer.close();
    _flutterTts.stop();
    _audioPlayer.dispose();
    super.dispose();
  }

  // --- 5. TALKBACK MOS INTERFEYS ---
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Colors.black,
        title: Semantics(
          header: true,
          label: "NUR ovozli yordamchi",
          child: const Text("NUR AI", style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold)),
        ),
      ),
      body: Column(
        children: [
          Expanded(
            flex: 3,
            child: Semantics(
              label: "Kamera oynasi. Hujjatni to'g'ri tuting.",
              child: _cameraController != null && _cameraController!.value.isInitialized
                  ? Stack(
                      fit: StackFit.expand,
                      children: [
                        CameraPreview(_cameraController!),
                        Container(
                          decoration: BoxDecoration(
                            border: Border.all(
                              color: _isDocumentAligned ? Colors.greenAccent : Colors.amber,
                              width: 6,
                            ),
                          ),
                        ),
                      ],
                    )
                  : const Center(child: CircularProgressIndicator(color: Colors.amber)),
            ),
          ),
          Expanded(
            flex: 2,
            child: Container(
              width: double.infinity,
              padding: const EdgeInsets.all(20),
              color: Colors.grey[900],
              child: SingleChildScrollView(
                child: Semantics(
                  liveRegion: true,
                  child: Text(
                    _statusText,
                    style: const TextStyle(fontSize: 20, color: Colors.white, height: 1.4),
                  ),
                ),
              ),
            ),
          ),
          Semantics(
            button: true,
            label: "Hujjatni hozir o'qish tugmasi",
            child: GestureDetector(
              onTap: _captureAndAnalyzeDocument,
              child: Container(
                height: 90,
                width: double.infinity,
                color: Colors.amber,
                alignment: Alignment.center,
                child: const Text(
                  "HUJJATNI O'QISH",
                  style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold, color: Colors.black),
                ),
              ),
            ),
          ),
        ],
      ),
    );
  }
}
