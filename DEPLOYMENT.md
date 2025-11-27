# 🚀 Deployment Guide - Fly.io

## ✅ Repository Setup Complete

Your API is now in a separate repository:
- **GitHub**: https://github.com/wacif/hackathon-api
- **Branch**: main
- **Status**: Ready to deploy

---

## 📋 Deploy to Fly.io (Step-by-Step)

### Step 1: Install Fly CLI

**On Linux/Mac:**
```bash
curl -L https://fly.io/install.sh | sh
```

**On Windows (PowerShell):**
```powershell
powershell -Command "iwr https://fly.io/install.ps1 -useb | iex"
```

### Step 2: Sign Up / Log In

```bash
flyctl auth login
```

This will open a browser window to authenticate.

### Step 3: Launch Your App

```bash
cd /home/wasi/Desktop/PIAIC-Hackathon/chatbot-api
flyctl launch
```

When prompted:
- **App Name**: Press Enter to use `hackathon-api` (or choose your own)
- **Organization**: Select your organization
- **Region**: Choose closest to you (e.g., `iad` for US East)
- **Would you like to set up a Postgresql database?**: **No**
- **Would you like to set up an Upstash Redis database?**: **No**
- **Would you like to deploy now?**: **No** (we need to set secrets first)

### Step 4: Set Environment Variables (Secrets)

```bash
# Set Qdrant URL
flyctl secrets set QDRANT_URL="https://5a552254-4803-497a-878d-712f2a402cf4.eu-central-1-0.aws.cloud.qdrant.io"

# Set Qdrant API Key
flyctl secrets set QDRANT_API_KEY="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhY2Nlc3MiOiJtIiwiZXhwIjoxNzY1OTA2MTE1fQ.r-Jj2l1fUt4LKXS93rkI0N0Kc1_ytoG7SleGZIANtOM"

# Set Gemini API Key
flyctl secrets set GEMINI_API_KEY="your_gemini_api_key_here"
```

### Step 5: Deploy

```bash
flyctl deploy
```

Wait for deployment (3-5 minutes). Fly will:
- Build Docker image
- Push to registry
- Deploy to your region
- Start the app

---

## 🔍 Verify Deployment

Once deployed, Fly will give you a URL like:
```
https://hackathon-api.fly.dev
```

### Test the API

#### 1. Health Check
```bash
flyctl open /health
# Or manually:
curl https://hackathon-api.fly.dev/health
```

Expected response:
```json
{
  "status": "healthy",
  "qdrant": "connected",
  "collection_exists": true,
  "gemini_configured": true,
  "agent": "gemini-2.5-flash-lite"
}
```

#### 2. Test Query
```bash
curl -X POST https://hackathon-api.fly.dev/query \
  -H "Content-Type: application/json" \
  -d '{"question": "What is Docusaurus?"}'
```

#### 3. Interactive Docs
```bash
flyctl open /docs
# Or visit: https://hackathon-api.fly.dev/docs
```

---

## ⚠️ Important Notes

### Free Tier Limitations

Fly.io free tier:
- ✅ 3 shared-cpu-1x 256MB VMs
- ✅ 160GB outbound data transfer
- ✅ Auto-stop/start machines (saves resources)
- ✅ Automatic HTTPS
- ✅ Global deployment
- ⚠️ Machines stop after inactivity
- ⚠️ First request after stop takes ~5-10 seconds

### Keep Running

Your app will auto-start on requests. To keep it always running:

```bash
# Disable auto-stop (uses more resources)
flyctl scale count 1 --max-per-region 1
```

Or upgrade to paid plan for better performance.

---

## 🔧 Troubleshooting

### Deployment Failed

**Check logs:**
```bash
flyctl logs
```

**Common issues:**
- Missing environment variables
- Docker build errors
- Port configuration issues

### API Returns 500 Error

**Check logs:**
```bash
flyctl logs --app hackathon-api
```

**Verify secrets:**
```bash
flyctl secrets list
```

**SSH into machine:**
```bash
flyctl ssh console
```

### Slow First Request

**Normal behavior:**
- Machines auto-stop after inactivity
- First request wakes machine (~5-10 seconds)
- Subsequent requests are fast

**Solutions:**
```bash
# Keep 1 machine always running
flyctl scale count 1 --max-per-region 1

# Or check machine status
flyctl status
```

---

## 🔄 Update Deployment

### Deploy Updates

```bash
# Make changes to your code
git add .
git commit -m "Update: description of changes"
git push origin main

# Deploy to Fly
flyctl deploy
```

### Quick Commands

```bash
# View logs
flyctl logs

# Check status
flyctl status

# Open app in browser
flyctl open

# SSH into machine
flyctl ssh console

# Restart app
flyctl apps restart hackathon-api
```

---

## 📊 Monitor Your API

### Fly Dashboard

Visit: https://fly.io/dashboard

- **Metrics**: CPU, Memory, Network
- **Logs**: Real-time logs via CLI
- **Monitoring**: Built-in monitoring

### Health Endpoint

Monitor with:
```bash
curl https://hackathon-api.fly.dev/health
```

### CLI Monitoring

```bash
# View metrics
flyctl metrics

# Monitor logs
flyctl logs --app hackathon-api

# Check machine status
flyctl status
```

---

## 🌐 Connect to Docusaurus

Once deployed, update your Docusaurus chatbot component:

```typescript
const API_URL = "https://hackathon-api.fly.dev";

async function queryAPI(question: string) {
  const response = await fetch(`${API_URL}/query`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({ question, max_results: 5 })
  });
  
  return await response.json();
}
```

---

## ✅ Deployment Checklist

- [ ] Repository pushed to GitHub
- [ ] Fly CLI installed
- [ ] Fly account created (`flyctl auth login`)
- [ ] App launched (`flyctl launch`)
- [ ] Secrets set (`flyctl secrets set`)
- [ ] Deployment successful (`flyctl deploy`)
- [ ] Health check returns 200
- [ ] Query endpoint works
- [ ] API docs accessible
- [ ] URL saved for frontend integration

---

## 📞 Quick Reference

| Item | Value |
|------|-------|
| **GitHub Repo** | https://github.com/wacif/hackathon-api |
| **Fly Dashboard** | https://fly.io/dashboard |
| **API Docs** | `https://hackathon-api.fly.dev/docs` |
| **Health Check** | `https://hackathon-api.fly.dev/health` |
| **Deploy Command** | `flyctl deploy` |
| **Logs** | `flyctl logs` |

---

## 🎉 Next Steps

1. ✅ Install Fly CLI
2. ✅ Deploy to Fly.io
3. ✅ Test all endpoints
4. ✅ Save API URL
5. ⏳ Build chatbot UI in Docusaurus
6. ⏳ Connect frontend to API
7. ⏳ Test end-to-end flow

---

## 🚀 Quick Start Commands

```bash
# Install Fly CLI
curl -L https://fly.io/install.sh | sh

# Login
flyctl auth login

# Navigate to project
cd /home/wasi/Desktop/PIAIC-Hackathon/chatbot-api

# Launch (first time)
flyctl launch

# Set secrets
flyctl secrets set QDRANT_URL="your_url"
flyctl secrets set QDRANT_API_KEY="your_key"
flyctl secrets set GEMINI_API_KEY="your_key"

# Deploy
flyctl deploy

# Open in browser
flyctl open
```

---

**Your API is ready to deploy to Fly.io! 🚀**

