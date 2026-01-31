# Ollama Setup Guide for Qwen3:8B Model

This guide helps you set up Ollama with Qwen3:8B model locally for your education app.

## Prerequisites

- Windows 10/11 (or macOS/Linux)
- At least 10GB of free disk space
- 8GB RAM minimum (16GB recommended for smooth operation)
- GPU support optional but recommended (NVIDIA CUDA or AMD ROCm)

## Step 1: Install Ollama

### Windows

1. Download Ollama from [ollama.ai](https://ollama.ai)
2. Run the installer and follow the installation wizard
3. Ollama will automatically start as a service on port 11434
4. Verify installation by opening PowerShell:

```powershell
curl http://localhost:11434/api/tags
```

You should see a JSON response (initially empty if no models are pulled yet).

### macOS

```bash
brew install ollama
ollama serve  # Start the server
```

### Linux

```bash
curl https://ollama.ai/install.sh | sh
ollama serve  # Start the server
```

## Step 2: Pull the Qwen3:8B Model

Open PowerShell and run:

```powershell
ollama pull qwen3:8b
```

This will download the model (~5GB). The download may take 5-15 minutes depending on your internet speed.

To verify the model is installed:

```powershell
ollama list
```

You should see `qwen3:8b` in the list.

## Step 3: Test the Model

### Using curl (from PowerShell)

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

### Using Python

```python
import requests

response = requests.post(
    'http://localhost:11434/api/generate',
    json={
        'model': 'qwen3:8b',
        'prompt': 'What is 2+2?',
        'stream': False
    }
)
print(response.json())
```

## Step 4: Configure Your App

1. Update `.env` file in the `backend` folder:

```env
# Ollama Configuration
LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen3:8b

# Keep these for backward compatibility
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
```

2. Install the Ollama Python client:

```powershell
cd backend
pip install ollama
```

Or update `requirements.txt` and install:

```bash
pip install -r requirements.txt
```

## Step 5: Verify Setup

Run the test script to verify Ollama integration:

```powershell
cd backend
python -m pytest test_ollama_integration.py
```

Or test manually:

```powershell
cd backend
python -c "from app.services.ollama_service import test_ollama_connection; test_ollama_connection()"
```

## Troubleshooting

### Ollama Server Not Running

**Windows**:
- Check if Ollama is in System Tray - click to open the GUI
- Or start manually: `ollama serve` in PowerShell

**macOS/Linux**:
```bash
ollama serve
```

### Model Not Found

Ensure the model is downloaded:

```powershell
ollama pull qwen3:8b
```

### Connection Refused

- Verify Ollama server is running on port 11434
- Check firewall settings
- Ensure `OLLAMA_BASE_URL` in `.env` is correct (default: `http://localhost:11434`)

### Out of Memory

- Reduce batch size in requests
- Close other applications
- Consider upgrading RAM or using a smaller model (e.g., `qwen2.5:7b`)

### Slow Response

This is normal for local LLMs. Qwen3:8B typically takes 5-30 seconds per response depending on hardware.
- GPU acceleration significantly speeds this up
- Consider running on a machine with NVIDIA GPU

## Model Comparison

### Qwen3:8B
- **Size**: ~5GB
- **Performance**: Good for most educational tasks
- **Speed**: 5-30s per response (CPU), 1-5s (GPU)
- **Specialties**: Strong in knowledge domains, instruction following

### Alternative Models

```powershell
ollama pull qwen2.5:7b      # Faster, slightly less capable
ollama pull mistral:7b      # Good for creative tasks
ollama pull neural-chat:7b  # Optimized for conversations
ollama pull llama2:7b       # Meta's model, good baseline
```

## API Endpoints

Your app will use these Ollama endpoints:

- `POST /api/generate` - Generate text
- `GET /api/tags` - List available models
- `POST /api/pull` - Pull a new model

See [Ollama API Documentation](https://github.com/ollama/ollama/blob/main/docs/api.md)

## Performance Tips

1. **Use GPU**: Install CUDA (NVIDIA) or ROCm (AMD) for 5-10x speedup
2. **Adjust Temperature**: Lower (0.3-0.5) for factual responses, higher (0.7-0.9) for creative
3. **Limit Tokens**: Set `num_predict` to limit response length
4. **Context Windows**: Qwen3:8B supports 32K context

## Keeping Ollama Running

### Windows Service (Recommended)

Ollama installs as a Windows Service. To check status:

```powershell
Get-Service | Where-Object {$_.Name -like "*ollama*"}
```

Start/Stop the service:

```powershell
Start-Service Ollama
Stop-Service Ollama
```

### Manual Start

```powershell
ollama serve
```

## Next Steps

1. ✅ Configure the app with the provided `ollama_service.py`
2. ✅ Update `.env` with Ollama settings
3. ✅ Test endpoints with the provided test script
4. ✅ Replace OpenAI calls in your services

See the implementation files:
- [ollama_service.py](backend/app/services/ollama_service.py) - New Ollama integration
- [Updated config.py](backend/app/config.py) - Configuration updates
- [ai_service_with_ollama.py](backend/app/services/ai_service.py) - Modified AI service

