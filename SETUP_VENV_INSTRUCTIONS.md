# Setup EDUAI Virtual Environment

## Current Situation

- Python 3.12 is **not installed** on your system
- You have Python 3.13.7 available
- Proxy configuration is blocking pip downloads

## Option 1: Use Python 3.13.7 (Recommended - Quickest)

The virtual environment has been created with Python 3.13.7. You can use it as-is:

```powershell
cd d:\Personal_App\education_app_2026\backend

# Activate the environment
.\EDUAI\Scripts\Activate.ps1

# Install packages (if proxy allows)
python -m pip install fastapi uvicorn[standard] psycopg2-binary python-dotenv pydantic python-multipart openai python-jose[cryptography] passlib[bcrypt] aiofiles
```

## Option 2: Install Python 3.12 First

1. Download Python 3.12 from: https://www.python.org/downloads/release/python-3120/
2. Install it (check "Add Python to PATH")
3. Then run the setup script:

```powershell
cd d:\Personal_App\education_app_2026\backend
.\setup_venv.ps1
```

## Option 3: Manual Setup (If Proxy Issues Persist)

### Step 1: Create/Recreate Virtual Environment

```powershell
cd d:\Personal_App\education_app_2026\backend

# Remove old one if exists
if (Test-Path EDUAI) { Remove-Item -Recurse -Force EDUAI }

# Create new one
python -m venv EDUAI
```

### Step 2: Download get-pip.py Manually

1. Download from: https://bootstrap.pypa.io/get-pip.py
2. Save to: `d:\Personal_App\education_app_2026\backend\get-pip.py`
3. Run:

```powershell
.\EDUAI\Scripts\python.exe get-pip.py
```

### Step 3: Install Packages

If you can access PyPI from a different network (mobile hotspot, home network):

```powershell
.\EDUAI\Scripts\Activate.ps1
pip install fastapi uvicorn[standard] psycopg2-binary python-dotenv pydantic python-multipart openai python-jose[cryptography] passlib[bcrypt] aiofiles
```

## After Setup

### Start Backend Server:

```powershell
cd d:\Personal_App\education_app_2026\backend
.\EDUAI\Scripts\Activate.ps1
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

### Start Frontend (in new terminal):

```powershell
cd d:\Personal_App\education_app_2026\frontend
npm install
npm run dev
```

## Verify Installation

```powershell
# Activate environment
.\EDUAI\Scripts\Activate.ps1

# Check packages
pip list

# Test import
python -c "import fastapi; print('FastAPI installed!')"
```

## Troubleshooting

### If pip still can't download packages:

1. **Fix proxy settings**: Edit `C:\Users\virab\AppData\Roaming\pip\pip.ini` and remove proxy settings
2. **Use different network**: Connect to mobile hotspot or home network
3. **Download wheels manually**: Download `.whl` files from PyPI and install locally

### If Python 3.12 is required:

Install Python 3.12 from python.org, then recreate the venv:
```powershell
py -3.12 -m venv EDUAI
```
