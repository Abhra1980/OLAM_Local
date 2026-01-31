`# Ollama Setup Guide - Complete End-to-End Documentation

A comprehensive guide to setting up and using **Ollama** with **Qwen3:8B** model for your education application.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Model Setup](#model-setup)
- [Configuration](#configuration)
- [Verification](#verification)
- [Testing](#testing)
- [Usage](#usage)
- [Performance Optimization](#performance-optimization)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Resources](#resources)

---

## Overview

### What is Ollama?

Ollama is a lightweight, open-source framework for running large language models (LLMs) locally on your machine. Instead of sending requests to cloud APIs (like OpenAI), all processing happens on your computer.

### Key Benefits

| Feature | Benefit |
|---------|---------|
| **Local Execution** | No data leaves your computer |
| **Privacy** | Complete data privacy guaranteed |
| **Cost** | Free to run (hardware only) |
| **Offline** | Works without internet connection |
| **Customizable** | 100+ models available |
| **Fast** | Instant access (no network latency) |

### Why Qwen3:8B?

- **Balanced Performance**: Good quality responses with reasonable speed
- **Memory Efficient**: ~5GB download, runs on standard hardware
- **Versatile**: Excellent for education, Q&A, and content generation
- **Well-Trained**: Strong performance on knowledge tasks

---

## Prerequisites

### System Requirements

#### Minimum
- **RAM**: 8GB (4GB model + 4GB OS/app)
- **Disk Space**: 10GB free (5GB model + overhead)
- **CPU**: Multi-core processor recommended
- **OS**: Windows 10/11, macOS 10.13+, Linux

#### Recommended
- **RAM**: 16GB (smoother operation)
- **Disk Space**: 20GB free
- **GPU**: NVIDIA CUDA or AMD ROCm for 5-10x speedup
- **Internet**: For initial setup and model download

### Software Prerequisites

- Python 3.8+ (for your app)
- pip (Python package manager)
- Basic command line knowledge
- Your education app with FastAPI backend

---

## Installation

### Windows

#### Method 1: Using Installer (Recommended)

1. **Download Ollama**
   - Visit [ollama.ai](https://ollama.ai)
   - Click "Download"
   - Download Windows installer

2. **Install**
   - Run `OllamaSetup.exe`
   - Follow the installation wizard
   - Accept default settings
   - Ollama will start automatically

3. **Verify Installation**
   ```powershell
   ollama --version
   ```
   
   Expected output:
   ```
   ollama version is 0.15.2
   ```

#### Method 2: Using Windows Package Manager (Chocolatey)

```powershell
choco install ollama
```

### macOS

#### Using Homebrew (Recommended)

```bash
brew install ollama
```

#### Manual Installation

1. Visit [ollama.ai](https://ollama.ai)
2. Download macOS installer
3. Run the DMG file
4. Drag Ollama to Applications

#### Start Ollama Service

```bash
# Start in background
brew services start ollama

# Or run in terminal (shows logs)
ollama serve
```

### Linux

#### Using Install Script (Recommended)

```bash
curl https://ollama.ai/install.sh | sh
```

#### Manual Installation

Visit [ollama.ai](https://ollama.ai) and download the Linux binary.

#### Start Ollama Service

```bash
# Start server
ollama serve

# In another terminal, pull models
ollama pull qwen3:8b
```

### Verify Installation on All Systems

```bash
# Test Ollama is installed
ollama --version

# Test Ollama server is running
curl http://localhost:11434/api/tags
```

Expected response:
```json
{"models":[]}
```

---

## Model Setup

### Download Qwen3:8B Model

The model download (~5GB) may take 5-15 minutes depending on internet speed.

#### Option 1: Command Line

```powershell
# Windows PowerShell
ollama pull qwen3:8b

# macOS/Linux
ollama pull qwen3:8b
```

You'll see progress:
```
pulling manifest
pulling 8934d3bdab21... [████████████████████████] 5.0 GB
pulling 1b4c5a2d8e5b... [████████████████████████] 1.2 GB
verifying sha256 digest
writing manifest
success
```

#### Option 2: GUI (If Available)

If Ollama has a GUI, you can use the interface to download models.

### Verify Model Installation

```powershell
ollama list
```

Expected output:
```
NAME            ID              SIZE    MODIFIED
qwen3:8b        1a2b3c4d5e6f    5.0 GB  2 minutes ago
```

### Optional: Download Additional Models

```powershell
# Faster version
ollama pull qwen2.5:7b

# Creative/Chat optimized
ollama pull neural-chat:7b

# Alternative options
ollama pull mistral:7b
ollama pull llama2:7b
```

---

## Configuration

### Create .env File

Navigate to your `backend/` directory and create or update `.env`:

```powershell
cd your_project/backend
```

Create `.env` file with:

```env
# ============================================
# LLM PROVIDER CONFIGURATION
# ============================================
LLM_PROVIDER=ollama

# ============================================
# OLLAMA CONFIGURATION (Local LLM)
# ============================================
# Ollama server URL (default runs on localhost:11434)
OLLAMA_BASE_URL=http://localhost:11434

# Model name
# Options: qwen3:8b (recommended), qwen2.5:7b, mistral:7b, neural-chat:7b, llama2:7b
OLLAMA_MODEL=qwen3:8b

# ============================================
# DATABASE CONFIGURATION (if using database)
# ============================================
DATABASE_URL=postgresql://user:password@host/database
NEON_DB_CONNECTION_STRING=your_connection_string

# ============================================
# AUTHENTICATION
# ============================================
JWT_SECRET_KEY=your-secret-key-change-in-production
JWT_ALGORITHM=HS256
JWT_EXPIRATION_HOURS=24

# ============================================
# TEACHING SETTINGS
# ============================================
MAX_RE_EXPLAIN_COUNT=3
SESSION_TIMEOUT_HOURS=24

# ============================================
# OpenAI (leave empty if using Ollama)
# ============================================
OPENAI_API_KEY=
```

### Update Python Requirements

Add to `requirements.txt`:

```txt
fastapi>=0.100.0
uvicorn[standard]>=0.23.0
requests>=2.31.0
ollama>=0.0.1
python-dotenv>=1.0.0
pydantic>=2.0.0
# ... other requirements
```

Install packages:

```powershell
pip install -r requirements.txt
```

---

## Verification

### Test 1: Check Ollama Installation

```powershell
ollama --version
```

Expected: Shows version (e.g., `ollama version is 0.15.2`)

### Test 2: Check Ollama Server

```powershell
curl http://localhost:11434/api/tags
```

Expected: JSON response with list of models (even if empty)

### Test 3: Check Model Availability

```powershell
ollama list
```

Expected: Shows `qwen3:8b` in the list

### Test 4: Test with PowerShell

```powershell
$body = @{
    model = "qwen3:8b"
    prompt = "What is 2+2?"
    stream = $false
} | ConvertTo-Json

curl.exe -X POST http://localhost:11434/api/generate `
  -H "Content-Type: application/json" `
  -d $body
```

Expected: JSON response with model's answer

### Test 5: Run Official Test Script

If your project has a test script:

```powershell
cd backend
python test_ollama_setup.py
```

Expected: All tests pass ✅

---

## Testing

### Test 1: Basic Generation

```python
import requests

url = "http://localhost:11434/api/generate"

payload = {
    "model": "qwen3:8b",
    "prompt": "Explain photosynthesis in one sentence.",
    "stream": False,
    "options": {
        "temperature": 0.7,
        "num_predict": 100
    }
}

response = requests.post(url, json=payload)
print(response.json()['response'])
```

### Test 2: Chat-Style Interaction

```python
import requests

url = "http://localhost:11434/api/generate"

messages = [
    {
        "role": "system",
        "content": "You are a helpful educational tutor."
    },
    {
        "role": "user",
        "content": "What is the capital of France?"
    }
]

# Convert to prompt format
prompt = "SYSTEM: You are a helpful educational tutor.\nUSER: What is the capital of France?\nASSISTANT:"

payload = {
    "model": "qwen3:8b",
    "prompt": prompt,
    "stream": False
}

response = requests.post(url, json=payload)
print(response.json()['response'])
```

### Test 3: Integration with Your App

Start your FastAPI app:

```powershell
cd backend
python -m uvicorn app.main:app --reload
```

Visit [http://localhost:8000/docs](http://localhost:8000/docs)

Test any endpoint that uses AI (e.g., teaching response, question generation)

---

## Usage

### In Your Python Code

```python
from app.services.ollama_service import get_ollama_service

service = get_ollama_service()

# Check if available
if service.is_available():
    # Generate text
    response = service.generate(
        prompt="Explain photosynthesis",
        temperature=0.7,
        max_tokens=200
    )
    print(response)

# List models
models = service.list_models()
print(models)
```

### Using ai_service Functions

```python
from app.services.ai_service import (
    generate_teaching_response,
    generate_check_question,
    evaluate_answer,
    re_explain_topic
)

# Generate teaching response
response = generate_teaching_response(
    session_id="student_123",
    user_message="I don't understand photosynthesis"
)

# Generate question
question = generate_check_question(session_id="student_123")

# Evaluate answer
evaluation = evaluate_answer(
    session_id="student_123",
    question="What is photosynthesis?",
    student_answer="It's how plants make food"
)

# Re-explain if student struggles
explanation = re_explain_topic(session_id="student_123")
```

### API Endpoints

All endpoints work the same with Ollama:

- `POST /api/teaching/generate` - Teaching responses
- `POST /api/questions/generate` - Question generation
- `POST /api/assessment/evaluate` - Answer evaluation
- `POST /api/teaching/check-question` - Comprehension questions
- etc.

---

## Performance Optimization

### 1. Adjust Temperature

```python
# For consistent, factual responses (teaching)
temperature=0.3  # Low = more predictable

# For balanced responses
temperature=0.7  # Medium = balanced

# For creative responses
temperature=0.9  # High = more varied
```

### 2. Control Response Length

```python
# Short responses (faster generation)
max_tokens=150

# Medium responses (default)
max_tokens=300

# Long responses (slower)
max_tokens=500
```

### 3. Optimize Prompts

- Be specific and concise
- Provide context upfront
- Use examples in prompts
- Avoid unnecessary words

### 4. Enable GPU Acceleration

**For NVIDIA GPUs (CUDA):**

1. Install NVIDIA driver
2. Install CUDA Toolkit
3. Install cuDNN
4. Ollama auto-detects and uses GPU

**Expected speedup**: 5-10x faster

**For AMD GPUs (ROCm):**

1. Install AMD driver
2. Install ROCm
3. Ollama auto-detects and uses GPU

### 5. Monitor Performance

```powershell
# Check CPU usage during generation
# Use Windows Task Manager (Ctrl+Shift+Esc)

# Check memory usage
tasklist /FI "IMAGENAME eq ollama.exe"

# Check temperature (NVIDIA)
nvidia-smi
```

---

## Troubleshooting

### Issue: "Connection refused" Error

**Problem**: Cannot connect to Ollama server

**Solutions**:
```powershell
# 1. Check if Ollama is running
Get-Service Ollama | Select Status

# 2. Start Ollama service
Start-Service Ollama

# 3. Or run manually
ollama serve

# 4. Verify connection
curl http://localhost:11434/api/tags
```

### Issue: "Model not found" Error

**Problem**: Ollama server runs but model is missing

**Solution**:
```powershell
# Pull the model
ollama pull qwen3:8b

# Verify
ollama list
```

### Issue: Very Slow Responses (30+ seconds)

**This is normal on CPU!** Local LLMs are slower than cloud APIs.

**Expected times**:
- CPU (8-core): 10-30 seconds
- GPU (NVIDIA): 1-5 seconds
- GPU (AMD): 3-8 seconds

**To speed up**:
1. Install GPU drivers
2. Use smaller model: `ollama pull qwen2.5:7b`
3. Reduce `max_tokens` parameter
4. Lower `temperature`

### Issue: "Out of memory" Error

**Problem**: Insufficient RAM

**Solutions**:
```powershell
# 1. Close other applications
# 2. Use smaller model
ollama pull qwen2.5:7b

# 3. Reduce batch size in code
# 4. Upgrade RAM (need 9-14GB for qwen3:8b)
```

### Issue: High CPU Usage

**This is normal during inference!**

Expected: 80-100% CPU usage while generating responses.

**Not a problem unless**:
- System becomes unresponsive
- Temperatures exceed 90°C
- Process crashes

### Issue: JSON Parse Errors

**Problem**: Response not valid JSON

**Solutions**:
```powershell
# 1. Restart Ollama
Restart-Service Ollama

# 2. Check model is responsive
ollama serve

# 3. Check logs for errors
```

### Issue: Ollama Won't Start (Windows)

**Solution**:
```powershell
# 1. Check service status
Get-Service Ollama | Select Status

# 2. Restart service
Restart-Service Ollama

# 3. Start manually (shows errors)
ollama serve

# 4. Check firewall
# Make sure port 11434 is not blocked
```

---

## FAQ

### Q: Is my data safe with Ollama?

**A**: Yes! All data stays on your computer. Nothing is sent to external servers.

### Q: Can I use Ollama offline?

**A**: Yes! Once the model is downloaded, Ollama works completely offline.

### Q: How much bandwidth does downloading the model use?

**A**: ~5GB for qwen3:8b. Download takes 5-15 minutes on typical internet.

### Q: Can I use multiple models?

**A**: Yes! Download multiple models and switch in code:

```python
# Download multiple models
ollama pull qwen3:8b
ollama pull llama2:7b
ollama pull mistral:7b

# Use different models for different tasks
response1 = service.generate(prompt="...", model="qwen3:8b")
response2 = service.generate(prompt="...", model="llama2:7b")
```

### Q: What if I want to switch back to OpenAI?

**A**: Just update .env:

```env
LLM_PROVIDER=openai
OPENAI_API_KEY=your_key_here
```

No code changes needed!

### Q: How do I update the model?

**A**: Pull the latest version:

```powershell
ollama pull qwen3:8b
```

### Q: Can I run multiple Ollama instances?

**A**: Not recommended. One instance handles multiple requests sequentially.

### Q: How do I stop Ollama?

**Windows**:
```powershell
Stop-Service Ollama
```

**macOS/Linux**:
```bash
brew services stop ollama
# Or press Ctrl+C if running ollama serve
```

### Q: Does Ollama work on ARM (Apple Silicon)?

**A**: Yes! Apple Silicon (M1/M2/M3) is fully supported and optimized.

### Q: Can I use Ollama on a server?

**A**: Yes! Configure firewall to allow port 11434 from your app.

---

## Resources

### Official Resources

- **Ollama Website**: https://ollama.ai
- **GitHub Repository**: https://github.com/ollama/ollama
- **Model Library**: https://ollama.ai/library
- **API Documentation**: https://github.com/ollama/ollama/blob/main/docs/api.md

### Model Information

- **Qwen Models**: https://ollama.ai/library/qwen3
- **Model Comparison**: https://ollama.ai/library
- **Benchmarks**: Check GitHub for performance comparisons

### Related Documentation

- FastAPI: https://fastapi.tiangolo.com
- Python Requests: https://requests.readthedocs.io
- Environment Variables: https://www.dotenv.org/docs

---

## Quick Reference

### Essential Commands

```powershell
# Installation
ollama --version              # Check version
ollama pull qwen3:8b         # Download model
ollama list                  # List models
ollama serve                 # Start server

# Testing
curl http://localhost:11434/api/tags  # Check server
ollama run qwen3:8b                   # Interactive mode

# Service (Windows)
Get-Service Ollama           # Check status
Start-Service Ollama         # Start service
Stop-Service Ollama          # Stop service
Restart-Service Ollama       # Restart service
```

### Environment Variables

```env
LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen3:8b
```

### Python Code

```python
# Check availability
service = get_ollama_service()
if service.is_available():
    response = service.generate(prompt="...", max_tokens=200)

# List models
models = service.list_models()

# Check specific model
if service.model_exists("qwen3:8b"):
    # Use it
    pass
```

---

## Checklist for GitHub

- [x] Ollama downloaded and installed
- [x] Model (qwen3:8b) downloaded
- [x] `.env` file configured
- [x] `requirements.txt` updated
- [x] Server tested and verified
- [x] Documentation complete
- [x] App tested with Ollama
- [x] All endpoints working

---

## Version History

| Date | Version | Changes |
|------|---------|---------|
| 2026-01-31 | 1.0 | Initial documentation |

---

## Contributing

Found an issue or have a suggestion? Please:
1. Check existing documentation
2. Run troubleshooting steps
3. Create an issue with details
4. Include system info and error messages

---

## License

This documentation is provided as-is for educational purposes.

---

## Support

For issues:
1. Check **Troubleshooting** section above
2. Check **FAQ** section
3. Visit [Ollama GitHub Issues](https://github.com/ollama/ollama/issues)
4. Check system logs and error messages

---

**Last Updated**: January 31, 2026  
**Status**: ✅ Complete and Ready for Production  
**Framework**: FastAPI + Python  
**Local LLM**: Ollama + Qwen3:8B

---

**Ready to get started? Follow the Installation section above!** 🚀
