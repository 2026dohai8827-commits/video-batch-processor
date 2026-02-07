# 🎬 Video Batch Processor - Tool Xử Lý Video Hàng Loạt

## 📋 Mô tả
Tool tự động xử lý hàng loạt video bằng cách:
1. Quét folder video
2. Phân tích nội dung video bằng Gemini Vision AI
3. Tạo giọng đọc từ text mô tả (TTS)
4. Thêm phụ đề tự động
5. Render video mới bằng FFmpeg

## 🎯 Tính năng chính
✅ Xử lý batch video tự động
✅ AI phân tích video nội dung (Gemini Vision)
✅ Text-to-Speech (TTS) tạo giọng đọc
✅ Tạo phụ đề tự động từ mô tả video
✅ FFmpeg render video với audio + subtitle + title
✅ Hỗ trợ xử lý đa định dạng video (mp4, avi, mov)
✅ Log chi tiết quá trình xử lý

## 📦 Cài đặt

### Yêu cầu
- Python 3.8+
- FFmpeg
- Google Cloud API key (cho Gemini Vision)
- TTS API key (Google Cloud hoặc ElevenLabs)

### Bước cài đặt
```bash
# 1. Clone repository
git clone https://github.com/2026dohai8827-commits/video-batch-processor.git
cd video-batch-processor

# 2. Tạo virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# 3. Cài đặt dependencies
pip install -r requirements.txt

# 4. Cài FFmpeg
# macOS: brew install ffmpeg
# Ubuntu: sudo apt-get install ffmpeg
# Windows: Tải từ https://ffmpeg.org/download.html

# 5. Cấu hình API keys
cp config.example.json config.json
# Chỉnh sửa config.json với API keys của bạn
```

## 🚀 Cách sử dụng

### 1. Chuẩn bị folder video
```
project/
├── videos/
│   ├── video1.mp4
│   ├── video2.avi
│   └── video3.mov
├── config.json
└── main.py
```

### 2. Chỉnh sửa config.json
```json
{
  "gemini_api_key": "YOUR_GEMINI_API_KEY",
  "tts_service": "google",  // or "elevenlabs"
  "tts_api_key": "YOUR_TTS_API_KEY",
  "input_folder": "videos/",
  "output_folder": "output/",
  "language": "vi",
  "font_path": "Arial.ttf"
}
```

### 3. Chạy tool
```bash
python main.py
```

## 📁 Cấu trúc thư mục
```
video-batch-processor/
├── main.py                 # File chính chạy tool
├── config.json            # Cấu hình API keys
├── requirements.txt       # Dependencies
├── README.md             # Hướng dẫn này
├── modules/
│   ├── gemini_vision.py   # Phân tích video bằng Gemini
│   ├── tts_processor.py   # Text-to-Speech
│   ├── subtitle_gen.py    # Tạo phụ đề
│   ├── ffmpeg_render.py   # Render video FFmpeg
│   └── utils.py          # Hàm tiện ích
├── videos/               # Folder input video
└── output/              # Folder output video xử lý
```

## 🔧 Module chi tiết

### gemini_vision.py
Phân tích video bằng Google Gemini Vision API
```python
from modules.gemini_vision import analyze_video
description = analyze_video("video.mp4")
# Output: "Một con mèo chạy qua, người cười vui vẻ..."
```

### tts_processor.py
Chuyển text thành giọng đọc WAV
```python
from modules.tts_processor import text_to_speech
text_to_speech("Mô tả video...", "output.wav")
```

### subtitle_gen.py
Tạo file phụ đề SRT từ text
```python
from modules.subtitle_gen import create_subtitle
create_subtitle("Mô tả...", "output.srt", duration=10)
```

### ffmpeg_render.py
Render video với audio + subtitle + title
```python
from modules.ffmpeg_render import render_video
render_video("input.mp4", "audio.wav", "subs.srt", "output.mp4")
```

## 💡 Ví dụ flow xử lý

```
input: video1.mp4
  ↓
[Gemini Vision] Phân tích nội dung
  ↓ "Con mèo chạy, người cười"
[TTS] Tạo audio_1.wav
  ↓
[Subtitle] Tạo subs_1.srt
  ↓
[FFmpeg] Ghép video + audio + subtitle + title
  ↓
output: final_video1.mp4 ✅
```

## 🛠️ Troubleshooting

**Lỗi: "FFmpeg not found"**
- Cài đặt FFmpeg: `brew install ffmpeg` (macOS) hoặc `sudo apt-get install ffmpeg` (Linux)

**Lỗi: "API key invalid"**
- Kiểm tra lại config.json
- Đảm bảo API key có quyền truy cập

**Video output không có âm thanh**
- Kiểm tra FFmpeg version: `ffmpeg -version`
- Đảm bảo file audio WAV được tạo đúng

## 📝 License
MIT License - Tự do sử dụng cho mục đích cá nhân và thương mại

## 👨‍💻 Tác giả
2026dohai8827-commits

## 📧 Liên hệ
Nếu có vấn đề, vui lòng tạo Issue trên GitHub