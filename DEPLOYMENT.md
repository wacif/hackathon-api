# 🚀 Deployment Guide - Render

## ✅ Repository Setup Complete

Your API is now in a separate repository:
- **GitHub**: https://github.com/wacif/hackathon-api
- **Branch**: main
- **Status**: Ready to deploy

---

## 📋 Deploy to Render (Step-by-Step)

### Step 1: Sign Up / Log In to Render

1. Go to https://render.com
2. Sign up or log in with GitHub
3. Authorize Render to access your repositories

### Step 2: Create New Web Service

1. Click **"New +"** button (top right)
2. Select **"Web Service"**
3. Click **"Connect a repository"**
4. Find and select **"hackathon-api"**
5. Click **"Connect"**

### Step 3: Configure Service

Fill in the following settings:

#### Basic Settings
- **Name**: `hackathon-api` (or your preferred name)
- **Region**: Choose closest to you (e.g., Oregon, Frankfurt)
- **Branch**: `main`
- **Root Directory**: Leave empty
- **Environment**: `Python 3`
- **Build Command**: `pip install -r requirements.txt`
- **Start Command**: `uvicorn main:app --host 0.0.0.0 --port $PORT`

#### Instance Type
- **Plan**: `Free` (or upgrade if needed)

### Step 4: Add Environment Variables

Click **"Advanced"** → **"Add Environment Variable"**

Add these three variables:

1. **QDRANT_URL**
   ```
   Value: https://5a552254-4803-497a-878d-712f2a402cf4.eu-central-1-0.aws.cloud.qdrant.io
   ```

2. **QDRANT_API_KEY**
   ```
   Value: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhY2Nlc3MiOiJtIiwiZXhwIjoxNzY1OTA2MTE1fQ.r-Jj2l1fUt4LKXS93rkI0N0Kc1_ytoG7SleGZIANtOM
   ```

3. **GEMINI_API_KEY**
   ```
   Value: [Your Gemini API Key]
   ```

### Step 5: Deploy

1. Click **"Create Web Service"**
2. Wait for deployment (5-10 minutes)
3. Watch the logs for any errors

---

## 🔍 Verify Deployment

Once deployed, Render will give you a URL like:
```
https://hackathon-api.onrender.com
```

### Test the API

#### 1. Health Check
```bash
curl https://hackathon-api.onrender.com/health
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
curl -X POST https://hackathon-api.onrender.com/query \
  -H "Content-Type: application/json" \
  -d '{"question": "What is Docusaurus?"}'
```

#### 3. Interactive Docs
Visit: `https://hackathon-api.onrender.com/docs`

---

## ⚠️ Important Notes

### Free Tier Limitations

Render's free tier:
- ✅ 750 hours/month (enough for 24/7)
- ⚠️ Spins down after 15 minutes of inactivity
- ⚠️ First request after spin-down takes ~30 seconds
- ✅ Automatic HTTPS
- ✅ Custom domain support

### Keep Alive (Optional)

To prevent spin-down, you can:

1. **Use a ping service** (e.g., UptimeRobot, Cron-job.org)
   - Ping your `/health` endpoint every 10 minutes

2. **Upgrade to paid plan** ($7/month)
   - No spin-down
   - Faster performance

---

## 🔧 Troubleshooting

### Deployment Failed

**Check logs in Render dashboard:**
1. Go to your service
2. Click "Logs" tab
3. Look for error messages

**Common issues:**
- Missing environment variables
- Wrong Python version
- Dependency conflicts

### API Returns 500 Error

**Check:**
1. Environment variables are set correctly
2. Qdrant connection is working
3. Gemini API key is valid

**View logs:**
```bash
# In Render dashboard → Logs
```

### Slow First Request

**Normal behavior:**
- Free tier spins down after 15 minutes
- First request wakes it up (~30 seconds)
- Subsequent requests are fast

**Solutions:**
1. Use a ping service
2. Upgrade to paid plan
3. Accept the delay

---

## 🔄 Update Deployment

### Method 1: Git Push (Automatic)

```bash
# Make changes to your code
git add .
git commit -m "Update: description of changes"
git push origin main
```

Render will automatically redeploy!

### Method 2: Manual Deploy

1. Go to Render dashboard
2. Click your service
3. Click "Manual Deploy" → "Deploy latest commit"

---

## 📊 Monitor Your API

### Render Dashboard

- **Metrics**: CPU, Memory, Response times
- **Logs**: Real-time application logs
- **Events**: Deployment history

### Health Endpoint

Monitor with:
```bash
curl https://your-api.onrender.com/health
```

---

## 🌐 Connect to Docusaurus

Once deployed, update your Docusaurus chatbot component:

```typescript
const API_URL = "https://hackathon-api.onrender.com";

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
- [ ] Render account created
- [ ] Web service created
- [ ] Environment variables added
- [ ] Deployment successful
- [ ] Health check returns 200
- [ ] Query endpoint works
- [ ] API docs accessible
- [ ] URL saved for frontend integration

---

## 📞 Quick Reference

| Item | Value |
|------|-------|
| **GitHub Repo** | https://github.com/wacif/hackathon-api |
| **Render Dashboard** | https://dashboard.render.com |
| **API Docs** | `https://your-api.onrender.com/docs` |
| **Health Check** | `https://your-api.onrender.com/health` |

---

## 🎉 Next Steps

1. ✅ Deploy to Render
2. ✅ Test all endpoints
3. ✅ Save API URL
4. ⏳ Build chatbot UI in Docusaurus
5. ⏳ Connect frontend to API
6. ⏳ Test end-to-end flow

---

**Your API is ready to deploy! 🚀**

