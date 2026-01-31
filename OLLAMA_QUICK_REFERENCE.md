# Ollama Setup - Quick Reference Card

## 🚀 Quick Start (5 minutes)

### 1. Install Ollama
```powershell
# Download from https://ollama.ai and run installer
# Or check if already installed:
ollama --version
```

### 2. Pull Model
```powershell
ollama pull qwen3:8b
```

### 3. Configure App
Update `backend/.env`:
```env
LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen3:8b
OPENAI_API_KEY=
```

### 4. Install Dependencies
```powershell
cd backend
pip install requests ollama
```

### 5. Test
```powershell
python test_ollama_setup.py
```

---

## 📋 Installation Commands

### Windows PowerShell

```powershell
# Install Ollama
# Visit https://ollama.ai and download

# Download Qwen3:8B (runs automatically)
ollama pull qwen3:8b

# List models
ollama list

# Check if running
curl http://localhost:11434/api/tags

# Test with Python
cd backend
pip install requests ollama
python test_ollama_setup.py

# Run app
python -m uvicorn app.main:app --reload
```

### macOS

```bash
# Install Ollama
brew install ollama

# Or download from https://ollama.ai

# Start server
ollama serve

# In another terminal:
ollama pull qwen3:8b
```

### Linux

```bash
# Install Ollama
curl https://ollama.ai/install.sh | sh

# Start server
ollama serve

# In another terminal:
ollama pull qwen3:8b
```

---

## 🔍 Verification Steps

```powershell
# 1. Check Ollama is running
curl http://localhost:11434/api/tags

# 2. Check model is installed
ollama list

# 3. Test model generation
$body = @{model = "qwen3:8b"; prompt = "Hello"; stream = $false} | ConvertTo-Json
curl -X POST http://localhost:11434/api/generate -H "Content-Type: application/json" -d $body

# 4. Test Python integration
python test_ollama_setup.py

# 5. Test with app
python -m uvicorn app.main:app --reload
# Open http://localhost:8000/docs
```

---

## 📁 Files Modified/Created

```
backend/
├── app/
│   ├── config.py                    ✏️ UPDATED (added OLLAMA settings)
│   └── services/
│       ├── ai_service.py            ❌ OLD (save as backup)
│       ├── ai_service_original.py   💾 BACKUP
│       ├── ai_service_with_ollama.py ✅ NEW (move to ai_service.py)
│       └── ollama_service.py        ✨ NEW (Ollama integration)
├── .env.example                     ✏️ UPDATED (Ollama config)
├── requirements.txt                 ✏️ ADD: requests, ollama
└── test_ollama_setup.py            ✨ NEW (verification script)

Root/
├── OLLAMA_SETUP.md                 ✨ NEW (detailed setup guide)
├── MIGRATION_OLLAMA_GUIDE.md       ✨ NEW (migration from OpenAI)
└── OLLAMA_QUICK_REFERENCE.md       ✨ NEW (this file)
```

---

## ⚙️ Configuration Reference

### .env File

```env
# Choose provider
LLM_PROVIDER=ollama          # or "openai"

# Ollama settings
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen3:8b

# Keep empty if using Ollama
OPENAI_API_KEY=
```

### Available Models

| Model | Size | Speed | Quality | Command |
|-------|------|-------|---------|---------|
| qwen3:8b | 5GB | Medium | Excellent | `ollama pull qwen3:8b` |
| qwen2.5:7b | 4GB | Fast | Good | `ollama pull qwen2.5:7b` |
| mistral:7b | 4GB | Fast | Good | `ollama pull mistral:7b` |
| neural-chat:7b | 4GB | Fast | Good | `ollama pull neural-chat:7b` |
| llama2:7b | 4GB | Medium | Good | `ollama pull llama2:7b` |
| qwen3:14b | 8GB | Slow | Excellent | `ollama pull qwen3:14b` |

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Connection refused | Start Ollama: `ollama serve` or restart service |
| Model not found | Run `ollama pull qwen3:8b` |
| Slow responses | Normal! CPU: 5-30s, GPU: 1-5s. Add GPU for speed |
| Out of memory | Close apps, use smaller model, or add RAM |
| High CPU usage | Normal during inference |

---

## 📊 Performance Expectations

### Qwen3:8B Response Times

| Hardware | Time Per Response |
|----------|------------------|
| CPU (8 cores) | 10-30 seconds |
| GPU (NVIDIA RTX 3060) | 2-5 seconds |
| GPU (NVIDIA RTX 4090) | 1-2 seconds |
| GPU (AMD Radeon) | 3-8 seconds |

### Memory Usage

| Component | RAM Required |
|-----------|-------------|
| OS | 2-4 GB |
| Model (qwen3:8b) | 6-8 GB |
| App + Database | 1-2 GB |
| **Total** | **9-14 GB** |

---

## 🔧 Maintenance

### Keep Model Updated

```powershell
# Check for updates (pull latest version)
ollama pull qwen3:8b

# Remove old versions
ollama rm qwen3:8b  # Removes all versions
```

### Service Management

```powershell
# Check status
Get-Service Ollama

# Start
Start-Service Ollama

# Stop
Stop-Service Ollama

# Restart
Restart-Service Ollama
```

### Logs

```powershell
# Windows service logs
Get-EventLog -LogName Application | Where-Object {$_.Source -like "*Ollama*"}

# Manual server logs (when running: ollama serve)
# Displayed in terminal
```

---

## 🔄 Switching Back to OpenAI

If you need to revert:

1. Update `.env`:
```env
LLM_PROVIDER=openai
OPENAI_API_KEY=your_key
```

2. Restore `ai_service.py`:
```powershell
Move-Item ai_service.py ai_service_with_ollama.py
Move-Item ai_service_original.py ai_service.py
```

3. Restart app

---

## 📚 Learning Resources

- **Ollama Website**: https://ollama.ai
- **GitHub**: https://github.com/ollama/ollama
- **API Docs**: https://github.com/ollama/ollama/blob/main/docs/api.md
- **Model Hub**: https://ollama.ai/library

---

## 💡 Tips & Tricks

1. **Better Responses**: Lower temperature (0.3-0.5) for teaching
2. **Faster Responses**: Reduce `max_tokens` parameter
3. **More Choices**: Use alternative models from the table above
4. **Better Performance**: Install GPU drivers (CUDA/ROCm)
5. **Privacy**: All data stays local with Ollama
6. **Cost**: Free to run (only hardware cost)

---

## ✅ Checklist

- [ ] Ollama installed (`ollama --version`)
- [ ] Model downloaded (`ollama list` shows qwen3:8b)
- [ ] .env configured with OLLAMA settings
- [ ] `pip install requests ollama` completed
- [ ] `test_ollama_setup.py` passes all tests
- [ ] App starts without errors
- [ ] API endpoints respond correctly
- [ ] Teaching responses generate without errors

---

**Last Updated**: January 31, 2026

For detailed information, see:
- `OLLAMA_SETUP.md` - Complete installation guide
- `MIGRATION_OLLAMA_GUIDE.md` - Migration from OpenAI
