# 📁 Google Drive Search Agent

A conversational AI agent that helps you search and discover files in Google Drive using natural language.

**Tech Stack:** Python · FastAPI · LangChain · Groq (LLM) · Streamlit · Google Drive API

---

## 🗂️ Project Structure

```
drive-agent/
├── backend/
│   ├── main.py          # FastAPI app
│   ├── agent.py         # LangChain agent
│   ├── drive_tool.py    # Google Drive search tool
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── app.py           # Streamlit UI
│   ├── requirements.txt
│   └── .env.example
└── render.yaml          # Deployment config
```

---

## ⚙️ Setup — Step by Step

### Step 1: Get a FREE Groq API Key
1. Go to https://console.groq.com
2. Sign up (free)
3. Go to **API Keys** → Create new key
4. Copy the key

---

### Step 2: Setup Google Drive Service Account

1. Go to https://console.cloud.google.com
2. Create a new project (or use existing)
3. Go to **APIs & Services** → **Enable APIs** → Enable **Google Drive API**
4. Go to **APIs & Services** → **Credentials** → **Create Credentials** → **Service Account**
5. Give it any name → Click Done
6. Click on the service account → **Keys** tab → **Add Key** → **JSON**
7. A JSON file will download — keep it safe!
8. Copy the **service account email** (looks like: name@project.iam.gserviceaccount.com)

---

### Step 3: Share Drive Folder with Service Account

1. Go to https://drive.google.com/drive/folders/1qkx58doSeYrcLjHPDysJyVJ36PsSqqlt
2. Make a copy to your Drive (Right click → Make a copy)
3. Open your copied folder
4. Click **Share** → paste the service account email → give **Viewer** access
5. Copy the folder ID from the URL:
   - URL: `drive.google.com/drive/folders/ABC123XYZ`
   - Folder ID: `ABC123XYZ`

---

### Step 4: Run Locally

**Backend:**
```bash
cd backend
pip install -r requirements.txt

# Create .env file
cp .env.example .env
# Edit .env and fill in your values

# Run
uvicorn main:app --reload
```

**Frontend (new terminal):**
```bash
cd frontend
pip install -r requirements.txt

# Create .env file
cp .env.example .env
# BACKEND_URL=http://localhost:8000

# Run
streamlit run app.py
```

Open http://localhost:8501 in your browser.

---

### Step 5: Deploy on Render (Backend) + Streamlit Cloud (Frontend)

**Deploy Backend on Render:**
1. Push code to GitHub
2. Go to https://render.com → New Web Service
3. Connect your GitHub repo
4. Set Root Directory: `backend`
5. Build Command: `pip install -r requirements.txt`
6. Start Command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
7. Add Environment Variables:
   - `GROQ_API_KEY` = your key
   - `GOOGLE_SERVICE_ACCOUNT_JSON` = paste entire JSON file content as one line
   - `DRIVE_FOLDER_ID` = your folder ID
8. Deploy! Copy the URL (e.g. https://drive-agent-backend.onrender.com)

**Deploy Frontend on Streamlit Cloud:**
1. Go to https://share.streamlit.io
2. Connect GitHub → select your repo
3. Set Main file path: `frontend/app.py`
4. Add Secret: `BACKEND_URL` = your Render backend URL
5. Deploy!

---

## 💬 Example Queries

| You say | Agent searches |
|---|---|
| Find all PDFs | `mimeType = 'application/pdf'` |
| Search for files named report | `name contains 'report'` |
| Find spreadsheets with budget | `name contains 'budget' and mimeType = 'application/vnd.google-apps.spreadsheet'` |
| Files modified after January 2024 | `modifiedTime > '2024-01-01T00:00:00'` |
| Find images | `mimeType contains 'image/'` |

---

## 🔑 Environment Variables

| Variable | Where to get it |
|---|---|
| `GROQ_API_KEY` | https://console.groq.com |
| `GOOGLE_SERVICE_ACCOUNT_JSON` | Google Cloud Console → Service Account → JSON key |
| `DRIVE_FOLDER_ID` | From Google Drive folder URL |
| `BACKEND_URL` | Your Render deployment URL |
