# 🚀 ATS Resume Analyzer

> **AI-Powered Resume Screening, ATS Scoring & Job Description Matching Platform**

ATS Resume Analyzer is an AI-powered Applicant Tracking System designed to analyze resumes against job descriptions and provide detailed ATS scores, keyword analysis, skill validation, semantic matching, AI-powered feedback, and professional PDF reports.

The platform combines **Natural Language Processing, Machine Learning, Semantic Similarity, Generative AI, FastAPI, Streamlit, Supabase, Jinja2, and WeasyPrint** into a complete end-to-end resume analysis platform.

---

# ✨ Features

- 🎯 **Job Description Matching**
  - Keyword matching
  - Semantic similarity
  - Match percentage
  - Matched keywords
  - Missing keywords
  - Skill gap identification

- 🤖 **AI-Powered Resume Analysis**
  - ATS compatibility analysis
  - Resume content analysis
  - Keyword analysis
  - Skill validation
  - Formatting analysis
  - Resume quality analysis
 


- 📊 **ATS Scoring**
  - Overall ATS score
  - Formatting score
  - Keyword score
  - Content score
  - Skill validation score
  - ATS compatibility score

- 📑 **Professional PDF Reports**
  - ATS Score
  - Component Scores
  - Resume Summary
  - Job Description Comparison
  - Match Percentage
  - Semantic Similarity
  - Matched Keywords
  - Missing Keywords
  - Skill Validation
  - Skill Gaps
---

# 🎯 Project Objective

The objective of ATS Resume Analyzer is to help job seekers understand how effectively their resume matches a particular job description.

Instead of relying only on exact keyword matching, the system combines:

**Keyword Matching + Semantic Similarity + NLP + Machine Learning + Generative AI**

to generate a more detailed resume analysis.

The platform provides actionable insights instead of returning only a basic resume score.

---


# 📊 ATS Scoring System

The application evaluates resumes using multiple scoring components.

| Component | Weight |
|---|---:|
| Formatting | 20% |
| Keywords | 25% |
| Content | 25% |
| Skill Validation | 15% |
| ATS Compatibility | 15% |
| **Total** | **100%** |

---

# 🎯 Job Description Matching

The system compares the uploaded resume against a target Job Description.

The analysis includes:

- Match Percentage
- Keyword Match
- Semantic Similarity
- Matched Keywords
- Missing Keywords
- Skill Gaps


# 🔄 Application Workflow

User  
↓  
Authentication  
↓  
Upload Resume  
↓  
Resume Parser  
↓  
Text Extraction  
↓  
NLP Processing  
↓  
Skills + Keywords + Resume Sections  
↓  
Job Description Analysis  
↓  
Keyword Matching + Semantic Similarity + Skill Gap  
↓  
ATS Scoring Engine  
↓  
Formatting + Keywords + Content + Skills + ATS Compatibility  
↓  
Groq LLM  
↓  
AI Feedback  
↓  
Analysis Result  
↓  
PDF Report Generation

---

# 🏗️ System Architecture

    ┌──────────────────────┐
    │        USER          │
    └──────────┬───────────┘
               │
               ▼
    ┌──────────────────────┐
    │ Streamlit Frontend   │
    │                      │
    │ • Authentication     │
    │ • Resume Upload      │
    │ • ATS Dashboard      │
    │ • Analysis Result    │
    │ • PDF Export         │
    └──────────┬───────────┘
               │
               │ REST API
               ▼
    ┌──────────────────────┐
    │   FastAPI Backend    │
    │                      │
    │ • API Routes         │
    │ • Validation         │
    │ • Authentication     │
    └──────────┬───────────┘
               │
       ┌───────┼───────────────┐
       │       │               │
       ▼       ▼               ▼
    ┌───────────────┐  ┌───────────────┐  ┌───────────────┐
    │ Resume Parser │  │Resume Analyzer│  │   Supabase    │
    │               │  │               │  │               │
    │ PDF/DOC/DOCX  │  │ NLP + ML      │  │ Auth / Data   │
    │ Text Extract  │  │ ATS Scoring   │  │               │
    └───────┬───────┘  └───────┬───────┘  └───────────────┘
            │                   │
            │                   ▼
            │          ┌──────────────────┐
            │          │    AI / ML Layer │
            │          │                  │
            │          │ • spaCy          │
            │          │ • Transformers   │
            │          │ • Semantic Match │
            │          │ • Groq LLM       │
            │          └────────┬─────────┘
            │                   │
            └───────────────────┤
                                ▼
                     ┌──────────────────────┐
                     │   Analysis Result    │
                     │                      │
                     │ • ATS Score          │
                     │ • Keywords           │
                     │ • Skills             │
                     │ • JD Match           │
                     │ • AI Feedback        │
                     └──────────┬───────────┘
                                │
                                ▼
                     ┌──────────────────────┐
                     │  Report Generator    │
                     │                      │
                     │     HTML + CSS       │
                     └──────────┬───────────┘
                                │
                                ▼
                     ┌──────────────────────┐
                     │      WeasyPrint      │
                     │                      │
                     │     PDF Report       │
                     └──────────────────────┘

---

# 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Backend | Python, FastAPI, Uvicorn, Pydantic, HTTPX |
| Frontend | Streamlit, HTML, CSS |
| NLP | spaCy |
| Machine Learning | Scikit-learn |
| Semantic AI | Sentence Transformers |
| Generative AI | Groq LLM |
| Database | Supabase |
| Authentication | JWT, Supabase Auth |
| Templates |
| PDF | WeasyPrint |
| API | REST API |
| Development | Git, GitHub, VS Code, Conda |

---


# 📄 Supported Resume Formats

The application supports:

- PDF
- DOC
- DOCX

### Maximum File Size

**10 MB**

---

# ⚙️ Environment Variables

Create a `.env` file in the project root.

    SUPABASE_URL=your_supabase_url
    SUPABASE_ANON_KEY=your_supabase_anon_key
    SUPABASE_KEY=your_supabase_service_role_key
    SUPABASE_JWT_SECRET=your_supabase_jwt_secret

    GROQ_API_KEY=your_groq_api_key

    SENTENCE_TRANSFORMER_MODEL=all-MiniLM-L6-v2



---

# 🚀 Installation

## 1. Clone the Repository

    git clone https://github.com/rahul18052005/ATS-Analyzer.git
    cd ATS-Analyzer

## 2. Create Conda Environment

    conda create -n ats-analyzer python=3.12

## 3. Activate the Environment

    conda activate ats-analyzer

## 4. Install Dependencies

    pip install -r requirements.txt

## 5. Install WeasyPrint Dependencies

For Windows:

    conda install -c conda-forge pango cairo glib

---

# ▶️ Running the Backend

From the project root:

    uvicorn backend.main:app --reload

Backend:

    http://127.0.0.1:8000

---

# ▶️ Running the Frontend

Open another terminal.

Activate the environment:

    conda activate ats-analyzer

Run Streamlit:

    streamlit run frontend/streamlit_app.py

The application will open in your browser.


---

# 📈 Analysis Output

The analysis response can contain:

- ATS Score
- Component Scores
- Issues Summary
- Detailed Feedback
- JD Match Analysis
- Skill Validation Details
- Missing Keywords
- Matched Keywords
- Skills
- Interpretation

---

# 🛡️ Git Configuration

Make sure `.gitignore` contains:

    .env
    .venv/
    __pycache__/
    *.pyc
---

# 🎓 Learning Outcomes

This project demonstrates practical experience with:

- Python
- FastAPI
- REST API Development
- Streamlit
- Natural Language Processing
- Machine Learning
- Semantic Search
- Sentence Transformers
- Generative AI
- Large Language Models
- Groq
- Supabase
- JWT Authentication
- Resume Parsing
- PDF Generation
- HTML/CSS
- Git
- GitHub

---

# 🌟 Project Highlights

This project demonstrates an end-to-end AI application architecture:

    Frontend
       ↓
    REST API
       ↓
    FastAPI Backend
       ↓
    Resume Processing
       ↓
    NLP + ML
       ↓
    Semantic Analysis
       ↓
    LLM Processing
       ↓
    ATS Scoring
       ↓
    Report Generation
       ↓
    PDF

The project combines:

**AI + ML + NLP + Generative AI + LLM + Backend Development + REST API + Database + Authentication + Document Processing**

into one complete application.

---

# 👨‍💻 Author

## Rahul Hor

**Computer Science Engineering | AI/ML | Generative AI | RAG | Agentic AI**
