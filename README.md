# PIAIC Hackathon - RAG Chatbot API

AI-powered chatbot API using FastAPI, Qdrant, and Gemini for retrieval-augmented generation (RAG).

## 🚀 Features

- **FastAPI** - Modern, fast web framework
- **Gemini 2.5 Flash Lite** - Google's latest AI model
- **Qdrant** - Vector database for semantic search
- **FastEmbed** - Lightweight embedding model
- **RAG** - Retrieval-Augmented Generation for accurate responses

## 📋 Prerequisites

- Python 3.12+
- Qdrant Cloud account (free tier)
- Google Gemini API key

## 🛠️ Local Setup

### 1. Clone the Repository

```bash
git clone git@github.com:wacif/hackathon-api.git
cd hackathon-api
```

### 2. Create Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file:

```bash
QDRANT_URL=your_qdrant_cluster_url
QDRANT_API_KEY=your_qdrant_api_key
GEMINI_API_KEY=your_gemini_api_key
```

### 5. Run Data Ingestion

```bash
python ingestion.py
```

### 6. Start the Server

```bash
uvicorn main:app --reload
```

The API will be available at: http://localhost:8000

## 📚 API Endpoints

### Health Check
```bash
GET /health
```

### Query Book Content (RAG)
```bash
POST /query
Content-Type: application/json

{
  "question": "What is Docusaurus?",
  "max_results": 5
}
```

### Query Selected Text
```bash
POST /query-selection
Content-Type: application/json

{
  "question": "Explain this concept",
  "selected_text": "Your selected text here..."
}
```

### List Collections
```bash
GET /collections
```

## 🌐 Deployment to Render

### 1. Push to GitHub

```bash
git add .
git commit -m "Initial commit"
git push origin main
```

### 2. Create New Web Service on Render

1. Go to https://render.com
2. Click "New +" → "Web Service"
3. Connect your GitHub repository
4. Configure:
   - **Name**: hackathon-api
   - **Environment**: Python 3
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `uvicorn main:app --host 0.0.0.0 --port $PORT`

### 3. Add Environment Variables

In Render dashboard, add:
- `QDRANT_URL`
- `QDRANT_API_KEY`
- `GEMINI_API_KEY`

### 4. Deploy

Click "Create Web Service" and wait for deployment.

## 🏗️ Architecture

```
User Question
     ↓
FastAPI (/query)
     ↓
Agent (Gemini 2.5 Flash Lite)
     ↓
@function_tool
     ↓
search_book_content()
     ↓
FastEmbed → Qdrant
     ↓
Returns relevant chunks
     ↓
Agent synthesizes answer
     ↓
Response to user
```

## 📁 Project Structure

```
chatbot-api/
├── agent.py              # Agent with RAG tool
├── main.py               # FastAPI application
├── ingestion.py          # Data ingestion script
├── requirements.txt      # Python dependencies
├── .env                  # Environment variables (not in git)
├── .gitignore           # Git ignore rules
└── README.md            # This file
```

## 🔧 Technology Stack

- **FastAPI** - Web framework
- **Uvicorn** - ASGI server
- **Qdrant** - Vector database
- **FastEmbed** - Embedding model
- **OpenAI Agents SDK** - Agent framework
- **Gemini** - LLM provider

## 🧪 Testing

```bash
# Health check
curl http://localhost:8000/health

# Test query
curl -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{"question": "What is Docusaurus?"}'
```

## 📖 API Documentation

Once running, visit:
- **Interactive Docs**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

## 🔐 Security Notes

- Never commit `.env` file
- Rotate API keys regularly
- Use environment variables for all secrets
- Enable CORS only for trusted domains in production

## 📝 License

MIT License

## 🙏 Acknowledgments

- PIAIC for organizing the hackathon
- Google for Gemini API
- Qdrant for vector database
- OpenAI for Agents SDK

