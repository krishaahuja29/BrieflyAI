# BrieflyAI – AI-Powered Project Requirement Analyzer

BrieflyAI is an AI-powered project requirement analysis platform that transforms vague client requests into structured, actionable project briefs.

It helps developers and project teams understand what clients actually need by identifying confirmed requirements, ambiguous details, missing information, and important clarification questions before development begins.

## 🚀 Live Application

**Live Demo:** https://brieflyai-frontend.vercel.app

**Backend API:** https://brieflyai-backend-mnnv.onrender.com

**API Documentation:** https://brieflyai-backend-mnnv.onrender.com/docs

## 📌 Problem Statement

Client requirements are often incomplete, ambiguous, or expressed in informal language. Starting development without properly understanding these requirements can lead to incorrect assumptions, scope changes, delays, and unnecessary rework.

BrieflyAI addresses this problem by analyzing client requests and converting them into structured project documentation.

## 💡 Our Solution

BrieflyAI uses Large Language Models (LLMs) to analyze natural-language project descriptions and generate a structured project brief.

The system distinguishes between:
- **Confirmed Requirements:** Requirements explicitly supported by the client's description.
- **Needs Confirmation:** Requirements that are implied or ambiguous and require clarification.
- **Missing Requirements:** Important information that has not been provided.

It also generates prioritized clarification questions, allows clients to submit answers, updates requirement statuses, and exports the completed brief as a PDF.

## ✨ Key Features

### 1. AI-Powered Requirement Analysis
- Accepts natural-language project descriptions.
- Identifies the project domain and objective.
- Extracts functional and non-functional requirements.
- Identifies target users.
- Organizes requirements into meaningful categories.

### 2. Evidence-Based Requirement Verification
- Associates confirmed requirements with supporting client statements.
- Checks whether evidence exists in the original project description.
- Flags ambiguous or unsupported requirements for confirmation.
- Helps prevent assumptions from being treated as confirmed requirements.

### 3. Intelligent Clarification Questions
- Automatically generates questions for unresolved requirements.
- Prioritizes questions as Critical, Important, or Optional.
- Explains why each question matters.
- Links questions to their corresponding requirements.

### 4. Interactive Client Responses
- Allows users to submit answers to clarification questions.
- Saves client responses in the database.
- Updates requirement statuses based on the submitted answers.
- Maintains the updated project brief.

### 5. PDF Export
- Generates a downloadable Project Requirements Brief.
- Includes project overview, requirements, evidence, clarification questions, client answers, assumptions, and risks.
- Produces a structured, readable PDF document.

### 6. Persistent Data Storage
- Stores generated project briefs in MongoDB.
- Retrieves briefs using unique IDs.
- Saves client responses and requirement updates.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend development |
| Tailwind CSS | Frontend styling |
| Python | Backend development |
| FastAPI | REST API and backend framework |
| Groq API | Large Language Model integration |
| OpenAI GPT-OSS 120B | AI-powered requirement analysis |
| MongoDB Atlas | Database and persistent storage |
| PyMongo | MongoDB connectivity |
| Pydantic | Request and response validation |
| ReportLab | PDF generation |
| Vercel | Frontend deployment |
| Render | Backend deployment |
| Git & GitHub | Version control and collaboration |

## 🏗️ System Architecture

```text
                  USER
                    |
                    v
             REACT FRONTEND
                    |
                    v
              FASTAPI BACKEND
                    |
          +---------+---------+
          |                   |
          v                   v
      GROQ API            MONGODB ATLAS
          |                   |
          v                   |
   REQUIREMENT ANALYSIS       |
          |                   |
          v                   |
   EVIDENCE VERIFICATION      |
          |                   |
          v                   |
   STRUCTURED PROJECT BRIEF   |
          |                   |
          +---------+---------+
                    |
                    v
          CLARIFICATION QUESTIONS
                    |
                    v
             CLIENT ANSWERS
                    |
                    v
          REQUIREMENT UPDATES
                    |
                    v
             PDF GENERATION
                    |
                    v
            DOWNLOADABLE PDF
```

## 📂 Project Structure

```text
BrieflyAI/
│
├── backend/
│   ├── database/
│   │   ├── __init__.py
│   │   └── database.py
│   │
│   ├── pdf/
│   │   ├── __init__.py
│   │   └── pdf_generator.py
│   │
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── analyze.py
│   │   ├── answer.py
│   │   └── export.py
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── llm_service.py
│   │   └── verifier.py
│   │
│   ├── tests/
│   ├── main.py
│   ├── schemas.py
│   ├── prompts.py
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── ...
│
├── .gitignore
└── README.md
```

## ⚙️ API Endpoints

The backend exposes the following REST API endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend welcome message |
| GET | `/health` | Health check |
| POST | `/analyze` | Analyzes a client project description and generates a structured brief |
| POST | `/answer` | Saves a client answer and updates the linked requirement |
| GET | `/export/{brief_id}` | Generates and downloads the project brief as a PDF |

### Example: Analyze a Project

**POST `/analyze`**

Request:

```json
{
  "project_description": "I want to build an online food ordering platform for restaurants. Customers should be able to browse menus, add food items to their cart, place orders and track delivery. Restaurants should have an admin dashboard to manage menus and incoming orders. The platform should support online payments and customer registration."
}
```

The API returns a structured response containing:
- Brief ID
- Project domain and objective
- Target users
- Requirements and their statuses
- Supporting evidence
- Clarification questions
- Assumptions and risks

### Example: Submit a Client Answer

**POST `/answer`**

```json
{
  "brief_id": "your-brief-id",
  "question_id": "q1",
  "answer": "Yes, customers should be able to register using email and password."
}
```

### Example: Export Project Brief

**GET `/export/{brief_id}`**

Returns a downloadable PDF containing the generated project brief and saved client responses.

## 💻 Local Installation and Setup

### Prerequisites

- Python 3.10 or later
- Node.js and npm
- MongoDB Atlas account
- Groq API key
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/krishaahuja29/BrieflyAI.git

cd BrieflyAI
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend directory using `.env.example` as a reference.

Add your own credentials:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b

MONGODB_URI=your_mongodb_connection_string
DATABASE_NAME=brieflyai
```

**Important:** Never commit your actual API keys, database credentials, or `.env` file to GitHub.

### 4. Run the Backend

From the backend directory:

```bash
uvicorn main:app --reload
```

Backend runs at:

```text
http://localhost:8000
```

Interactive API documentation:

```text
http://localhost:8000/docs
```

### 5. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a frontend `.env` file and configure the backend URL:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Start the frontend:

```bash
npm run dev
```

Open the local frontend URL displayed in the terminal.

## ☁️ Deployment

BrieflyAI uses separate deployment services for its frontend and backend.

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | MongoDB Atlas |
| AI Integration | Groq API |

The frontend communicates with the deployed FastAPI backend through REST API requests.

## 🧪 Testing and Verification

The deployed application was tested using the following workflows:

- Backend health check returns a successful response.
- API documentation is accessible through Swagger UI.
- `/analyze` generates a structured project brief.
- Generated briefs are stored in MongoDB.
- `/answer` saves client responses and updates requirements.
- `/export/{brief_id}` generates a downloadable PDF.
- The PDF contains the project overview, requirements, clarification questions, and client answers.

## 👥 Team

- **Krisha Ahuja** – Backend, Data & Export Lead
- **Eshita Rathod** – Frontend & UX Lead
- **Jyothi Sree** – AI Integration, QA & Docs Lead

## 🔮 Future Enhancements

- Improved semantic verification of client evidence.
- More robust AI-based interpretation of client answers.
- User authentication and project management.
- Support for multiple project briefs and client workspaces.
- Enhanced requirement dependency detection.
- Advanced PDF customization and export options.
- Improved handling of conflicting or changing client requirements.

---

**BrieflyAI – Turning vague project ideas into clear, actionable requirements.**
