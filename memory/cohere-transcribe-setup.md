---
name: cohere-transcribe-setup
description: "Cài đặt Cohere Transcribe Web UI trên máy Windows, truy cập qua Tailscale"
metadata: 
  node_type: memory
  type: project
  originSessionId: bba95e4d-03e8-4349-9a97-b0b60ddcffbb
---

## Cohere Transcribe Web UI — Windows MIULED

### Vị trí
- **IP**: 100.83.173.73 (Tailscale: `miuled.tailc7e424.ts.net`)
- **Thư mục**: `C:\Users\black\cohere-transcribe-webui\`
- **Virtual env**: `venv\`
- **App script**: `app.py`
- **Log**: `webui.log`

### Thông số máy
- Ryzen 5 5600X, RTX 5060 Ti 16GB VRAM, 32GB RAM, Windows 11 Pro
- User SSH: `black` (key ed25519)

### Cài đặt
- PyTorch 2.11.0+cu128 (CUDA 12.8)
- Transformers 5.10.2
- Gradio 6.16.0
- yt-dlp 2026.3.17

### Web UI
- **URL**: http://100.83.173.73:7860 (qua Tailscale)
- **Port**: 7860
- **Model**: CohereLabs/cohere-transcribe-03-2026 (Apache 2.0)
- 3 tab: Audio 🎙️ | Video 🎬 | URL 🔗
- File tải từ URL tự động xóa sau xử lý
- Hỗ trợ 14 ngôn ngữ, mặc định tiếng Việt

### Bật/Tắt
- **Từ Mac**: `~/bin/cohere-on` / `~/bin/cohere-off`
- **Từ Windows Desktop**: `Cohere_ON.bat` / `Cohere_OFF.bat`
- Không tự động khởi động cùng Windows

### PowerShell scripts
- `start.ps1` — start detached process bằng WMI (survive SSH disconnect)
- `stop.ps1` — kill process on port 7860

**Ngày cài đặt**: 2026-06-06
