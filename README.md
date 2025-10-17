# Automated LLM-Driven Code Generator & Deployment System

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green.svg)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An intelligent automation system that receives task briefs, generates complete web applications using Google's Gemini AI, and automatically deploys them to GitHub Pages with zero manual intervention.

---

## 🎯 Overview

This project implements a **fully automated application builder and deployment pipeline** that:

- **Receives task requests** via REST API with natural language briefs
- **Generates complete applications** (HTML/CSS/JS) using Google Gemini 2.5 Flash
- **Creates GitHub repositories** automatically with proper structure
- **Deploys to GitHub Pages** with automatic configuration
- **Handles iterative updates** through surgical code modifications (Round 2+)
- **Processes attachments** including images as context for AI generation
- **Notifies evaluation servers** with deployment details

### Key Innovation: Surgical Updates

Round 2+ updates use a **"surgical mode"** approach that:
- Preserves existing application logic and structure
- Only modifies specific components requested in the brief
- Includes safety checks to prevent destructive rewrites
- Maintains README and LICENSE unless explicitly changed

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Task Sender (Instructor)                  │
│  • Sends task briefs with requirements                       │
│  • Includes attachments (images, data files)                 │
│  • Specifies evaluation criteria                             │
└─────────────────────┬───────────────────────────────────────┘
                      │ POST /ready
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                  FastAPI Server (main.py)                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  1. Receive & Validate Task (Secret Check)           │   │
│  │  2. Process Attachments (Data URIs, HTTP URLs)       │   │
│  │  3. Call Gemini API with Context                     │   │
│  │  4. Generate Files (index.html, README, LICENSE)     │   │
│  │  5. Setup GitHub Repository (Create/Clone)           │   │
│  │  6. Commit & Push to GitHub                          │   │
│  │  7. Configure GitHub Pages                           │   │
│  │  8. Notify Evaluation Server                         │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                    GitHub Repository                         │
│  • Auto-created with proper structure                        │
│  • Contains generated application files                      │
│  • MIT License included                                      │
│  • Professional README.md                                    │
│  • GitHub Pages enabled and deployed                         │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                  Evaluation Server (Optional)                │
│  • Receives deployment notifications                         │
│  • Runs automated checks                                     │
│  • Stores results for grading                                │
└─────────────────────────────────────────────────────────────┘
```

---

## 🚀 Features

### Core Capabilities

#### 🤖 AI-Powered Code Generation
- Uses **Google Gemini 2.5 Flash** for fast, high-quality code generation
- Generates complete single-page applications with embedded CSS/JS
- Supports **Tailwind CSS** for responsive, modern UIs
- Processes image attachments as visual context for generation

#### 🔄 Multi-Round Workflow
- **Round 1**: Full application generation from scratch
- **Round 2+**: Surgical updates that preserve existing functionality
- Safety mechanisms to prevent destructive code rewrites
- Automatic preservation of README and LICENSE files

#### 📦 Smart Attachment Handling
- Processes **Data URIs** (base64-encoded files)
- Fetches files from **HTTP/HTTPS URLs**
- Supports **images** as visual context for Gemini
- Saves attachments locally alongside generated code
- Embeds proper file references in generated HTML

#### 🔧 GitHub Integration
- Automatic repository creation with proper configuration
- Git operations via **GitPython** library
- GitHub Pages configuration with retry logic
- Handles branch creation and force-push scenarios
- Proper authentication using personal access tokens

#### 🛡️ Production-Ready Features
- **Concurrent task processing** with semaphore-based rate limiting
- **Comprehensive logging** with file and console output
- **Graceful error handling** with exponential backoff retries
- **Health check endpoint** for monitoring
- **Status endpoint** for tracking active tasks
- **Log viewing endpoint** for debugging

#### 🐳 Docker Support
- **Multi-stage Dockerfile** for optimized builds
- **Non-root user** for security best practices
- **Layer caching** for faster rebuilds
- Ready for **Hugging Face Spaces** deployment
- Port configuration via environment variables

---

## 🛠️ Technologies Used

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Web Framework** | FastAPI | High-performance async REST API |
| **AI Model** | Google Gemini 2.5 Flash | Code generation & understanding |
| **Version Control** | GitPython | Automated Git operations |
| **HTTP Client** | httpx | Async HTTP requests |
| **Container** | Docker | Portable deployment |
| **Frontend** | Tailwind CSS | Responsive UI generation |
| **Hosting** | GitHub Pages | Static site deployment |
| **Logging** | Python logging | Comprehensive tracking |
| **Validation** | Pydantic | Request/response validation |

---

## 📋 Prerequisites

- **Python 3.10+**
- **Git** installed and configured
- **GitHub Account** with Personal Access Token
- **Google AI Studio Account** (for Gemini API key)
- **Docker** (optional, for containerized deployment)

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd <project-directory>
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

**requirements.txt contents:**
```txt
fastapi==0.100.0
uvicorn[standard]==0.23.0
httpx==0.24.1
GitPython==3.1.32
pydantic==2.0.0
pydantic-settings==2.0.0
python-dotenv==1.0.0
```

### 3. Configure Environment Variables

Create a `.env` file in the project root:

```env
# Google Gemini API Configuration
GEMINI_API_KEY=your_gemini_api_key_here

# GitHub Configuration
GITHUB_TOKEN=ghp_your_personal_access_token
GITHUB_USERNAME=your_github_username

# Security
STUDENT_SECRET=your_secret_key_for_authentication

# Optional: Logging and Performance
LOG_FILE_PATH=logs/app.log
MAX_CONCURRENT_TASKS=2
KEEP_ALIVE_INTERVAL_SECONDS=30
```

### 4. Get Required API Keys

#### 🔑 Google Gemini API Key

1. Visit: https://aistudio.google.com/app/apikey
2. Sign in with your Google account
3. Click **"Get API Key"** → **"Create API key"**
4. Copy the key and add to `.env` as `GEMINI_API_KEY`

**Note**: Gemini 2.5 Flash offers generous free tier limits suitable for this project.

#### 🔑 GitHub Personal Access Token

1. Go to: https://github.com/settings/tokens
2. Click **"Generate new token (classic)"**
3. Set expiration and select scopes:
   - ✅ `repo` (Full control of private repositories)
   - ✅ `delete_repo` (optional, for cleanup)
4. Generate token and copy to `.env` as `GITHUB_TOKEN`

---

## 🎮 Usage

### Running Locally

#### Start the FastAPI Server

```bash
python main.py
```

Or using uvicorn directly:

```bash
uvicorn main:app --host 0.0.0.0 --port 7860 --reload
```

Server will be available at: `http://localhost:7860`

#### API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Service health check |
| `/ready` | POST | Submit task for processing |
| `/status` | GET | View last received task and active jobs |
| `/health` | GET | Health check with timestamp |
| `/logs?lines=200` | GET | View recent log entries |

---

### Submitting a Task

#### Example Task Request (Round 1)

```python
import requests

task_payload = {
    "task": "captcha-solver-demo-v1",
    "email": "student@example.com",
    "round": 1,
    "secret": "your_secret_key",
    "brief": "Create a CAPTCHA solver page that uses Tesseract.js for OCR. Accept image URLs via ?url= parameter. Display the image and extracted text. Use Bootstrap 5 for styling. Include a sample CAPTCHA from attachments.",
    "evaluation_url": "http://localhost:8001/evaluate",
    "nonce": "unique-nonce-123",
    "attachments": [
        {
            "name": "sample-captcha.png",
            "url": "data:image/png;base64,iVBORw0KGgo..."  # Base64 image
        }
    ]
}

response = requests.post(
    "http://localhost:7860/ready",
    json=task_payload,
    timeout=300
)

print(response.json())
```

#### Expected Response

```json
{
  "status": "ready",
  "message": "Task captcha-solver-demo-v1 received and processing started."
}
```

#### Example Task Request (Round 2)

```python
task_payload_round2 = {
    "task": "captcha-solver-demo-v1",  # Same task ID as Round 1
    "email": "student@example.com",
    "round": 2,
    "secret": "your_secret_key",
    "brief": "Add a file upload button with id='captcha-upload'. Support PNG, JPG formats. Display uploaded image and solve automatically. Keep URL parameter functionality working.",
    "evaluation_url": "http://localhost:8001/evaluate",
    "nonce": "unique-nonce-456",
    "attachments": []
}

response = requests.post(
    "http://localhost:7860/ready",
    json=task_payload_round2,
    timeout=300
)
```

---

### Deployment Results

After processing, you'll receive:

1. **GitHub Repository**: `https://github.com/<username>/<task-id>`
   - Complete source code
   - Professional README.md
   - MIT License
   - All attachments

2. **Live Application**: `https://<username>.github.io/<task-id>/`
   - Fully functional web app
   - Responsive design
   - Production-ready

3. **Evaluation Notification**: Sent to `evaluation_url`
   ```json
   {
     "email": "student@example.com",
     "task": "captcha-solver-demo-v1",
     "round": 1,
     "nonce": "unique-nonce-123",
     "repo_url": "https://github.com/username/captcha-solver-demo-v1",
     "commit_sha": "abc123def456...",
     "pages_url": "https://username.github.io/captcha-solver-demo-v1/"
   }
   ```

---

## 🐳 Docker Deployment

### Build the Docker Image

```bash
docker build -t llm-code-generator .
```

### Run the Container

```bash
docker run -d \
  -p 7860:7860 \
  --env-file .env \
  --name llm-generator \
  llm-code-generator
```

### View Logs

```bash
docker logs -f llm-generator
```

### Stop Container

```bash
docker stop llm-generator
docker rm llm-generator
```

---

## 🚀 Deploying to Hugging Face Spaces

### 1. Prepare Your Repository

```bash
# Ensure these files are present:
# - main.py
# - Dockerfile
# - requirements.txt
# - README.md
```

### 2. Create Space on Hugging Face

1. Go to: https://huggingface.co/new-space
2. Choose **Docker** as the SDK
3. Set **App Port** to `7860` (matches Dockerfile)
4. Clone the Space repository

### 3. Push Your Code

```bash
git clone https://huggingface.co/spaces/<username>/<space-name>
cd <space-name>

# Copy your files
cp /path/to/main.py .
cp /path/to/Dockerfile .
cp /path/to/requirements.txt .
cp /path/to/README.md .

# Commit and push
git add .
git commit -m "Initial deployment"
git push
```

### 4. Configure Secrets

In your Space settings, add:
- `GEMINI_API_KEY`
- `GITHUB_TOKEN`
- `GITHUB_USERNAME`
- `STUDENT_SECRET`

### 5. Access Your Space

Your API will be available at:
```
https://<username>-<space-name>.hf.space/
```

---

## 🔍 Monitoring and Debugging

### View Live Logs

```bash
# Last 200 lines
curl http://localhost:7860/logs?lines=200

# Last 500 lines
curl http://localhost:7860/logs?lines=500
```

### Check Status

```bash
curl http://localhost:7860/status
```

**Response:**
```json
{
  "last_received_task": {
    "task": "captcha-solver-demo-v1",
    "email": "student@example.com",
    "round": 1,
    "brief": "Create a CAPTCHA solver...",
    "time": "2024-01-15T10:30:00Z"
  },
  "running_background_tasks": 1
}
```

### Health Check

```bash
curl http://localhost:7860/health
```

---

## 🐛 Troubleshooting

### Common Issues

#### 1. **"Unauthorized: Secret mismatch"**
**Solution**: Ensure `STUDENT_SECRET` in `.env` matches the `secret` in your task payload.

#### 2. **"GEMINI_API_KEY not configured"**
**Solution**: 
- Check `.env` file has `GEMINI_API_KEY=your_key`
- Verify the key is valid at https://aistudio.google.com/app/apikey
- Ensure you haven't exceeded API quotas

#### 3. **GitHub API Errors (401, 403)**
**Solution**:
- Verify `GITHUB_TOKEN` is correct and not expired
- Check token has `repo` scope permissions
- Ensure 2FA is handled correctly

#### 4. **"main branch must exist" (GitHub Pages)**
**Solution**: The app includes retry logic with exponential backoff. Wait 30-60 seconds for automatic resolution.

#### 5. **Git Command Errors**
**Solution**:
- Ensure Git is installed: `git --version`
- Check Git credentials are configured
- Verify network connectivity to GitHub

#### 6. **Docker Container Won't Start**
**Solution**:
```bash
# Check logs
docker logs llm-generator

# Verify .env file is loaded
docker exec llm-generator env | grep GEMINI

# Rebuild without cache
docker build --no-cache -t llm-code-generator .
```

#### 7. **Gemini API Rate Limits**
**Solution**:
- Monitor usage at https://aistudio.google.com/app/apikey
- Reduce `MAX_CONCURRENT_TASKS` in `.env`
- Wait for quota reset (typically 60 seconds)

---

## 📊 System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **CPU** | 2 cores | 4+ cores |
| **RAM** | 2 GB | 4+ GB |
| **Disk** | 5 GB | 10+ GB |
| **Network** | 10 Mbps | 50+ Mbps |
| **Python** | 3.10 | 3.11+ |

---

## 🔐 Security Best Practices

1. **Never commit `.env` file** to version control
   ```bash
   echo ".env" >> .gitignore
   ```

2. **Rotate secrets regularly**
   - GitHub tokens every 90 days
   - API keys when exposed

3. **Use environment-specific secrets**
   - Different keys for dev/staging/prod

4. **Limit token permissions**
   - Only grant necessary GitHub scopes

5. **Monitor API usage**
   - Set up alerts for unusual activity

---

## 📈 Performance Optimization

### Gemini API Optimization
- Use `gemini-2.5-flash-preview` for speed
- Set appropriate `max_tokens` limits
- Implement caching for repeated requests

### Concurrent Task Management
```env
# Adjust based on your system
MAX_CONCURRENT_TASKS=2  # Start conservative
```

### GitHub Operations
- Batch file operations when possible
- Use shallow clones for Round 2+
- Enable Git LFS for large files

---


## 📝 License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---



Last Updated: January 2024
