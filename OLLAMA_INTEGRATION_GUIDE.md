# Ollama + Qwen3:8B Integration Guide

Complete guide to integrate Ollama with Qwen3:8B model into your education app.

## 📖 Table of Contents

1. [Quick Start (5 minutes)](#quick-start)
2. [What You Get](#what-you-get)
3. [Installation Steps](#installation-steps)
4. [Configuration](#configuration)
5. [Testing](#testing)
6. [Usage](#usage)
7. [Troubleshooting](#troubleshooting)
8. [Performance Tips](#performance-tips)

---

## Quick Start

### 1️⃣ Install Ollama

**Windows:**
- Download from [ollama.ai](https://ollama.ai)
- Run the installer
- Ollama starts automatically

Verify:
```powershell
curl http://localhost:11434/api/tags
```

### 2️⃣ Download Model

```powershell
ollama pull qwen3:8b
```

⏱️ Takes 5-15 minutes depending on internet speed.

### 3️⃣ Update .env

Edit `backend/.env`:
```env
LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen3:8b
```

### 4️⃣ Install Packages

```powershell
cd backend
pip install -r requirements.txt
```

### 5️⃣ Test Integration

```powershell
python test_ollama_setup.py
```

✅ You're done! Your app now uses Ollama locally.

---

## What You Get

### ✨ Benefits

| Feature | Benefit |
|---------|---------|
| **Local Execution** | No data leaves your computer |
| **No API Keys** | No OpenAI/external service required |
| **No Cost** | Free to run (hardware only) |
| **Offline Operation** | Works without internet |
| **Privacy** | Complete data privacy |
| **Customizable** | Use different models |

### ⚡ Trade-offs

| Item | Ollama | OpenAI |
|------|--------|--------|
| **Speed** | 5-30s (CPU), 1-5s (GPU) | <1s (cloud) |
| **Cost** | Free | $$ per request |
| **Privacy** | ✅ Local only | ❌ Sent to servers |
| **Models** | 100+ available | Limited to OpenAI |
| **Internet** | Optional | Required |

---

## Installation Steps

### Step 1: Download and Install Ollama

#### Windows
1. Visit [ollama.ai](https://ollama.ai)
2. Download Windows installer
3. Run `OllamaSetup.exe`
4. Follow the installation wizard
5. Ollama automatically starts as a service

#### macOS
```bash
brew install ollama
ollama serve  # Start server
```

#### Linux
```bash
curl https://ollama.ai/install.sh | sh
ollama serve  # Start server
```

### Step 2: Download Qwen3:8B Model

Open PowerShell and run:
```powershell
ollama pull qwen3:8b
```

Expected output:
```
pulling manifest
pulling 8934d3bdab21... [████████████████████████] 5.0 GB
pulling 1b4c5a2d8e5b... [████████████████████████] 1.2 GB
verifying sha256 digest
writing manifest
success
```

Check installation:
```powershell
ollama list
```

Should show:
```
NAME            ID              SIZE    MODIFIED
qwen3:8b        1a2b3c4d5e6f    5.0 GB  2 minutes ago
```

### Step 3: Verify Ollama Works

Test the API:
```powershell
$body = @{
    model = "qwen3:8b"
    prompt = "Hello, what is 2+2?"
    stream = $false
} | ConvertTo-Json

curl.exe -X POST http://localhost:11434/api/generate `
  -H "Content-Type: application/json" `
  -d $body
```

Should return JSON with the model's response.

### Step 4: Update Your App

#### Option A: Quick Setup (Replace ai_service.py)

```powershell
cd d:\Personal_App\education_app_2026_olama\backend\app\services

# Backup original
Copy-Item ai_service.py ai_service_original.py

# Replace with Ollama version
Copy-Item ai_service_with_ollama.py ai_service.py
```

#### Option B: Manual Integration

Copy these files to your backend:

1. **`ollama_service.py`** → `backend/app/services/`
   - Contains the `OllamaService` class
   - Handles all Ollama API interactions

2. **Update `ai_service.py`** with Ollama support
   - Add import: `from app.services.ollama_service import get_ollama_service`
   - Replace the client initialization
   - Update functions to use `_generate_with_llm()`

### Step 5: Configure Environment

Edit `backend/.env`:

```env
# LLM Provider
LLM_PROVIDER=ollama

# Ollama Configuration
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen3:8b

# OpenAI (leave empty when using Ollama)
OPENAI_API_KEY=
```

### Step 6: Install Dependencies

```powershell
cd backend
pip install -r requirements.txt
```

This installs:
- `requests>=2.31.0` - For HTTP calls to Ollama
- `ollama>=0.0.1` - Python client for Ollama

---

## Configuration

### Environment Variables

```env
# REQUIRED
LLM_PROVIDER=ollama                          # Use Ollama instead of OpenAI
OLLAMA_BASE_URL=http://localhost:11434       # Where Ollama runs
OLLAMA_MODEL=qwen3:8b                        # Which model to use
```

### Optional Settings

In `ai_service.py`, you can adjust LLM behavior:

```python
# Teaching responses
response = _generate_with_llm(
    messages=[...],
    temperature=0.5,        # Lower = more consistent (good for teaching)
    max_tokens=300          # Limit response length
)

# Question generation
response = _generate_with_llm(
    messages=[...],
    temperature=0.7,        # Medium = balanced
    max_tokens=200          # Shorter questions
)

# Answer evaluation
response = _generate_with_llm(
    messages=[...],
    temperature=0.3,        # Low = more strict evaluation
    max_tokens=300
)
```

### Model Selection

Choose the best model for your use case:

```powershell
# Balanced (Recommended)
ollama pull qwen3:8b

# Faster, smaller
ollama pull qwen2.5:7b

# Creative/Chat optimized
ollama pull neural-chat:7b

# Alternative options
ollama pull mistral:7b
ollama pull llama2:7b
ollama pull qwen3:14b        # Larger, slower, more capable
```

---

## Testing

### Method 1: Run Test Script

```powershell
cd backend
python test_ollama_setup.py
```

This verifies:
- ✅ Python packages installed
- ✅ Ollama server running
- ✅ Model available
- ✅ Connection working
- ✅ Generation functioning

### Method 2: Manual Testing

```python
from app.services.ollama_service import get_ollama_service

service = get_ollama_service()

# Check server
print(service.is_available())  # Should be True

# List models
print(service.list_models())  # Should include 'qwen3:8b'

# Generate text
response = service.generate(
    "What is photosynthesis?",
    temperature=0.7,
    max_tokens=200
)
print(response)
```

### Method 3: Test with API

```powershell
# Start the app
cd backend
python -m uvicorn app.main:app --reload

# In another terminal, test an endpoint
curl http://localhost:8000/api/teaching/generate -X POST `
  -H "Content-Type: application/json" `
  -d '{"session_id": "test", "message": "What is photosynthesis?"}'
```

---

## Usage

### In Your Code

All existing functions work the same:

```python
from app.services.ai_service import (
    generate_teaching_response,
    generate_check_question,
    evaluate_answer,
    re_explain_topic,
    generate_custom_topic_content
)

# Generate teaching response
response = generate_teaching_response(
    session_id="student_123",
    user_message="I don't understand photosynthesis",
    action="dont_understand"
)

# Generate comprehension question
question = generate_check_question(session_id="student_123")

# Evaluate student answer
evaluation = evaluate_answer(
    session_id="student_123",
    question="What is photosynthesis?",
    student_answer="The process where plants make food"
)

# Re-explain if student is struggling
explanation = re_explain_topic(session_id="student_123")

# Generate content for custom topics
content = generate_custom_topic_content(
    board="CBSE",
    class_level="10",
    subject="Biology",
    chapter="Cell Division",
    topic="Meiosis"
)
```

### API Endpoints

No changes needed! Your existing API endpoints work as-is:

- `POST /api/teaching/generate` - Get teaching response
- `POST /api/questions/generate` - Generate questions
- `POST /api/assessment/evaluate` - Evaluate answers
- etc.

The LLM provider is selected automatically based on `.env` configuration.

---

## Troubleshooting

### Ollama Server Not Responding

**Problem**: `Connection refused` error

**Solutions**:
```powershell
# 1. Check if Ollama is running
Get-Service Ollama | Select Status

# 2. If stopped, start it
Start-Service Ollama

# 3. Or manually start
ollama serve

# 4. Verify connection
curl http://localhost:11434/api/tags

# 5. Check firewall
# Make sure port 11434 is not blocked
```

### Model Not Found

**Problem**: `Model 'qwen3:8b' not found`

**Solution**:
```powershell
# Pull the model
ollama pull qwen3:8b

# Verify it's installed
ollama list

# Check .env has correct model name
Get-Content backend\.env | Select-String OLLAMA_MODEL
```

### Slow Responses

**Problem**: Taking 30+ seconds for responses

**This is normal!** Local LLMs are slower than cloud APIs.

**Expected times**:
- CPU only: 10-30 seconds
- CPU (high-end): 5-10 seconds
- GPU (NVIDIA): 1-5 seconds
- GPU (AMD): 3-8 seconds

**Ways to speed up**:
1. Install GPU drivers (NVIDIA CUDA or AMD ROCm)
2. Use a smaller model: `ollama pull qwen2.5:7b`
3. Reduce `max_tokens` in `ai_service.py`
4. Lower `temperature` (less randomness = faster)

### Out of Memory Error

**Problem**: `CUDA out of memory` or `OOM error`

**Solutions**:
```powershell
# 1. Close other applications
# 2. Use smaller model
ollama pull qwen2.5:7b

# 3. Check available RAM
Get-WmiObject Win32_OperatingSystem | `
  Select-Object @{Name="MemoryGB";Expression={[math]::Round($_.TotalVisibleMemorySize/1024/1024,2)}}

# 4. Upgrade RAM if possible (need 9-14GB for qwen3:8b)
```

### High CPU Usage

**This is normal.** Qwen3:8B uses multiple cores during inference.

**Not a problem if**:
- Response generation is still working
- No system freeze
- Temperatures are normal (90°C or below)

**If too high**:
- Reduce `num_predict` / `max_tokens`
- Use smaller model
- Consider GPU acceleration

### JSON Parse Errors

**Problem**: `JSON decode error` when generating responses

**Causes**:
- Model response not valid JSON (for structured requests)
- Network interruption
- Ollama server crashed

**Solutions**:
```powershell
# 1. Restart Ollama
Restart-Service Ollama

# 2. Check model is still responsive
$body = @{model = "qwen3:8b"; prompt = "test"; stream = $false} | ConvertTo-Json
curl -X POST http://localhost:11434/api/generate -d $body

# 3. Check logs for errors
```

---

## Performance Tips

### 1. Optimize Temperature

```python
# For teaching (consistent, factual)
temperature=0.5  # Lower = more predictable

# For creative tasks
temperature=0.8  # Higher = more varied

# For evaluation
temperature=0.3  # Very low = strict judgment
```

### 2. Control Response Length

```python
# Short responses (faster)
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
- Shorter prompts = faster responses

### 4. Enable GPU Acceleration

**NVIDIA (CUDA)**:
1. Install NVIDIA driver
2. Install CUDA Toolkit
3. Ollama will auto-detect

**AMD (ROCm)**:
1. Install AMD driver
2. Install ROCm
3. Set environment: `set CUDA_VISIBLE_DEVICES=0`

**Expected speedup**: 5-10x faster than CPU

### 5. Monitor Performance

```powershell
# Check CPU usage during generation
# Task Manager → Performance tab

# Check memory usage
Get-WmiObject Win32_Process -Filter "Name='ollama.exe'" | `
  Select-Object @{Name="MemoryMB";Expression={$_.WorkingSetSize/1024/1024}}

# Check temperature (NVIDIA)
nvidia-smi
```

---

## Quick Reference

### Common Commands

```powershell
# View all installed models
ollama list

# Download a model
ollama pull qwen3:8b

# Remove a model
ollama rm qwen3:8b

# Run model directly (interactive)
ollama run qwen3:8b

# Service control
Start-Service Ollama
Stop-Service Ollama
Restart-Service Ollama
Get-Service Ollama

# Test API
curl http://localhost:11434/api/tags
```

### Environment Setup

```powershell
# In your project root
cd backend

# Create virtual environment (if using venv)
python -m venv venv
.\venv\Scripts\Activate

# Install dependencies
pip install -r requirements.txt

# Run app
python -m uvicorn app.main:app --reload

# Run tests
python test_ollama_setup.py
```

---

## Files Overview

### Created Files

- **`ollama_service.py`** - Ollama integration module
  - `OllamaService` class
  - API communication
  - Error handling

- **`ai_service_with_ollama.py`** - Updated AI service
  - Support for both OpenAI and Ollama
  - Automatic provider selection
  - Drop-in replacement

- **`test_ollama_setup.py`** - Verification script
  - Tests packages
  - Tests server connection
  - Tests model availability
  - Tests generation

### Documentation

- **`OLLAMA_SETUP.md`** - Detailed setup guide
- **`MIGRATION_OLLAMA_GUIDE.md`** - Migration from OpenAI
- **`OLLAMA_QUICK_REFERENCE.md`** - Quick reference card
- **This file** - Comprehensive integration guide

### Modified Files

- **`config.py`** - Added Ollama settings
- **`requirements.txt`** - Added requests and ollama
- **`.env.example`** - Updated with Ollama config

---

## Getting Help

### Verification

1. Run `python test_ollama_setup.py`
2. Check `.env` configuration
3. Verify Ollama server is running
4. Check model is downloaded

### Common Issues

See **Troubleshooting** section above.

### Resources

- **Ollama**: https://ollama.ai
- **GitHub**: https://github.com/ollama/ollama
- **Models**: https://ollama.ai/library
- **API Docs**: https://github.com/ollama/ollama/blob/main/docs/api.md

---

## Next Steps

1. ✅ Follow Quick Start section
2. ✅ Run verification tests
3. ✅ Update `.env` with Ollama settings
4. ✅ Replace `ai_service.py` with `ai_service_with_ollama.py`
5. ✅ Install dependencies: `pip install -r requirements.txt`
6. ✅ Start your app: `python -m uvicorn app.main:app --reload`
7. ✅ Test API endpoints

## Summary

You now have a complete local LLM setup using:
- **Ollama** - Local LLM server
- **Qwen3:8B** - Powerful open-source model
- **Education App** - Integrated for teaching

**Benefits**:
- 🔒 Complete privacy (no data leaves your computer)
- 💰 Free to run (no API costs)
- 🚀 Offline capability
- 🎯 Fully customizable

Enjoy your privacy-first, cost-effective AI education platform!

---

*Last Updated: January 31, 2026*
*For latest info: Check OLLAMA_SETUP.md and MIGRATION_OLLAMA_GUIDE.md*
