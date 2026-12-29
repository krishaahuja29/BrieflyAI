# BrieflyAI 🚀
### AI-Powered Project Requirement Analysis & Clarification Platform

BrieflyAI transforms rough project ideas into structured, actionable project requirements using AI. It helps users clarify their ideas, identify missing information, understand assumptions and risks, and generate professional project briefs.

## 🌟 Features

- **AI-Powered Analysis:** Converts natural-language project descriptions into structured requirements.
- **Smart Clarification:** Asks follow-up questions to resolve missing or ambiguous requirements.
- **Assumption Detection:** Identifies assumptions and potential project risks.
- **Evidence Verification:** Helps distinguish supported information from claims requiring confirmation.
- **Persistent History:** Stores project briefs using MongoDB.
- **PDF Export:** Generates downloadable PDF reports of analyzed project briefs.

## 🛠️ Tech Stack

### Frontend
- React
- Tailwind CSS
- JavaScript

### Backend
- Python
- FastAPI
- MongoDB Atlas
- Groq AI API
- PDF Generation

## 🏗️ Project Structure

```text
BrieflyAI/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── database/
│   ├── pdf/
│   ├── routers/
│   ├── services/
│   ├── tests/
│   ├── main.py
│   ├── prompts.py
│   ├── schemas.py
│   └── requirements.txt
│
└── README.md
```

## 🌐 Live Deployment

- **Frontend:** https://brieflyai-eight.vercel.app
- **Backend API:** https://brieflyai-backend-mnnv.onrender.com
- **API Documentation:** https://brieflyai-backend-mnnv.onrender.com/docs

## ⚙️ Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/krishaahuja29/BrieflyAI.git
cd BrieflyAI
```

### 2. Set up the backend

```bash
cd backend
python -m venv venv
```

Activate the virtual environment.

Windows:

```powershell
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables using the provided `.env.example` file. Add your own API keys and MongoDB connection string. Never commit actual secrets.

Start the backend:

```bash
uvicorn main:app --reload
```

Backend runs at `http://localhost:8000`.

### 3. Set up the frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend will run at the local Vite development URL shown in your terminal.

## 📡 Backend API

| Endpoint | Method | Purpose |
|---|---|---|
| `/analyze` | POST | Analyze project requirements |
| `/answer` | POST | Submit clarification answers |
| `/export/{brief_id}` | GET | Export project brief as PDF |
| `/briefs` | GET | Retrieve saved project briefs |
| `/briefs/{brief_id}` | GET | Retrieve a specific project brief |
| `/health` | GET | Check backend health |

Interactive API documentation is available at `/docs`.

## 🔮 Future Enhancements

- Frontend project history dashboard
- Shareable project brief links
- Additional collaboration features
- Enhanced project planning capabilities


## 📄 License

This project is intended for educational and demonstration purposes.
