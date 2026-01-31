# Migration Guide: OpenAI → Ollama (Qwen3:8B)

This guide helps you switch your education app from OpenAI to local Ollama Qwen3:8B model.

## Quick Start (3 Steps)

### Step 1: Install Ollama

**Windows:**
1. Download from [ollama.ai](https://ollama.ai)
2. Run the installer
3. Ollama will start automatically

Verify in PowerShell:
```powershell
curl http://localhost:11434/api/tags
```

### Step 2: Download the Model

```powershell
ollama pull qwen3:8b
```

Wait for download (~5GB, 5-15 minutes).

### Step 3: Update Your App

#### Update `.env` file:

```env
# LLM Configuration
LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen3:8b

# OpenAI (optional, leave empty if using Ollama)
OPENAI_API_KEY=
```

#### Update `backend/requirements.txt`:

Add this line:
```
ollama>=0.0.1
requests>=2.31.0
```

Then install:
```powershell
cd backend
pip install -r requirements.txt
```

#### Replace `ai_service.py`:

**Option A: Quick Replace (Full Ollama support)**
```powershell
cd backend/app/services
Move-Item ai_service.py ai_service_original.py
Move-Item ai_service_with_ollama.py ai_service.py
```

**Option B: Manual Update (Add Ollama support, keep OpenAI fallback)**

Copy the imports from `ai_service_with_ollama.py` and update the `_generate_with_llm()` function.

## Installation Files Provided

### 📄 Files Created:

1. **`OLLAMA_SETUP.md`** - Detailed setup guide
   - Installation instructions for all OS
   - Model download steps
   - Troubleshooting

2. **`backend/app/services/ollama_service.py`** - Ollama integration module
   - `OllamaService` class for API calls
   - Helper functions
   - Testing utilities

3. **`backend/app/services/ai_service_with_ollama.py`** - Updated AI service
   - Supports both OpenAI and Ollama
   - Automatic fallback if one is unavailable
   - Same function signatures as original

4. **`backend/test_ollama_setup.py`** - Test & verification script
   - Checks Python packages
   - Tests Ollama connection
   - Verifies model availability

### 🔧 Configuration Updates:

**`backend/app/config.py`** - Updated with:
```python
# Ollama Configuration (for local LLM)
OLLAMA_BASE_URL: str = os.getenv("OLLAMA_BASE_URL", "http://localhost:11434")
OLLAMA_MODEL: str = os.getenv("OLLAMA_MODEL", "qwen3:8b")
```

## Usage & Testing

### Test Ollama Connection

```powershell
cd backend
python test_ollama_setup.py
```

Output should show:
```
✅ SUCCESS: Ollama is properly configured!
   Server: http://localhost:11434
   Model: qwen3:8b
```

### Test with Python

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
```

### Test with cURL (PowerShell)

```powershell
$body = @{
    model = "qwen3:8b"
    prompt = "What is photosynthesis?"
    stream = $false
} | ConvertTo-Json

curl.exe -X POST http://localhost:11434/api/generate `
  -H "Content-Type: application/json" `
  -d $body
```

## Key Differences from OpenAI

| Feature | OpenAI | Ollama |
|---------|--------|--------|
| **Cost** | Pay per API call | Free (hardware only) |
| **Privacy** | Data sent to servers | All local |
| **Speed** | Fast (cloud) | Variable (5-30s CPU, 1-5s GPU) |
| **Models** | Limited to OpenAI | 100+ available |
| **Requires** | API key & internet | Local hardware |
| **Latency** | Network dependent | Local (no network delay) |

## API Compatibility

The `ai_service.py` now auto-detects which provider to use:

```python
# These functions work the same with both OpenAI and Ollama:
generate_teaching_response(session_id, user_message, action)
generate_check_question(session_id)
evaluate_answer(session_id, question, student_answer)
re_explain_topic(session_id)
generate_custom_topic_content(board, class_level, subject, chapter, topic)
```

No changes needed in routes or models!

## Troubleshooting

### Ollama server not responding

```powershell
# Check if running
curl http://localhost:11434/api/tags

# If error, restart Ollama
Get-Service Ollama | Restart-Service

# Or start manually
ollama serve
```

### Model not found error

```powershell
# Check installed models
ollama list

# Pull Qwen3:8B
ollama pull qwen3:8b
```

### Slow responses

This is normal for local LLMs. Expected times:
- CPU only: 5-30 seconds
- GPU (NVIDIA): 1-5 seconds
- GPU (AMD): 2-8 seconds

### Out of memory errors

Qwen3:8B requires ~6-8GB RAM. If you have less:
- Close other applications
- Use smaller model: `ollama pull qwen2.5:7b`

### High CPU usage

This is normal during inference. Qwen3:8B will use multiple CPU cores.

## Alternative Models

If Qwen3:8B is too slow or memory-hungry:

```powershell
# Smaller, faster models
ollama pull qwen2.5:7b          # Recommended alternative
ollama pull mistral:7b           # Good for creative tasks
ollama pull neural-chat:7b       # Optimized for chat
ollama pull llama2:7b            # Meta's model

# Larger, more capable models
ollama pull qwen3:14b           # More capable but slower
ollama pull neural-chat:13b     # Larger version
```

## Performance Tuning

### In `ai_service.py`, adjust:

```python
# Lower temperature for factual content (teaching)
temperature=0.5  # More consistent, less creative

# Higher temperature for creative tasks
temperature=0.9  # More varied responses

# Limit response length
max_tokens=200   # Shorter responses for faster generation
```

### Example for teaching responses:

```python
response = _generate_with_llm(
    messages=...,
    temperature=0.5,      # More consistent explanations
    max_tokens=300        # Concise but complete
)
```

## Keeping Ollama Running

### Windows Service (Recommended)

Ollama installs as a Windows Service. To check:

```powershell
# View service
Get-Service Ollama

# Start service
Start-Service Ollama

# Stop service
Stop-Service Ollama

# Restart service
Restart-Service Ollama
```

The service starts automatically on boot.

### Manual Start

```powershell
ollama serve
```

## Environment Variables Reference

Create or update `.env` in `backend/` folder:

```env
# Database
DATABASE_URL=your_db_connection_string
NEON_DB_CONNECTION_STRING=...

# LLM Selection
LLM_PROVIDER=ollama              # or "openai"

# Ollama Configuration
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen3:8b

# OpenAI (optional, only if using openai provider)
OPENAI_API_KEY=                  # Leave empty for Ollama

# JWT
JWT_SECRET_KEY=your_secret_key

# Teaching
MAX_RE_EXPLAIN_COUNT=3
SESSION_TIMEOUT_HOURS=24
```

## Next Steps

1. ✅ Follow the Quick Start section above
2. ✅ Run `python test_ollama_setup.py` to verify
3. ✅ Test with `python -m uvicorn app.main:app --reload`
4. ✅ Check FastAPI docs at `http://localhost:8000/docs`
5. ✅ Test endpoints through frontend

## Support & Resources

### Ollama Links
- Official: https://ollama.ai
- GitHub: https://github.com/ollama/ollama
- API Docs: https://github.com/ollama/ollama/blob/main/docs/api.md

### Model Information
- Qwen3:8B: https://ollama.ai/library/qwen3
- Model Hub: https://ollama.ai/library

### Common Issues
See `OLLAMA_SETUP.md` for detailed troubleshooting.

## Rollback to OpenAI

If you need to go back to OpenAI:

1. Update `.env`:
```env
LLM_PROVIDER=openai
OPENAI_API_KEY=your_api_key
```

2. Restore original `ai_service.py`:
```powershell
Move-Item ai_service.py ai_service_with_ollama.py
Move-Item ai_service_original.py ai_service.py
```

3. Restart your app

The changes are backward compatible!

