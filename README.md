# Career Velocity - AI-Powered Career Platform APIs

A comprehensive microservices architecture for career development, featuring AI-powered resume parsing, job recommendations, skill gap analysis, and an intelligent career chatbot.

## 🚀 Overview

This project consists of **4 FastAPI microservices** that work together to provide end-to-end career assistance:

1. **Resume Parser API** - Extracts skills from resumes (PDF, DOCX, TXT)
2. **Job Recommendation API** - Matches users with relevant jobs using AI
3. **Skill Gap Analysis API** - Identifies missing skills for high-paying jobs
4. **Career Chatbot API** - Interactive AI assistant for career guidance

## 📁 Project Structure

```
deployment/
├── resume-parser-api/          # Extract skills from uploaded resumes
│   ├── main.py                 # FastAPI application
│   ├── requirements.txt        # Python dependencies
│   ├── runtime.txt            # Python version
│   └── ...
│
├── job-recommendation-api/     # AI-powered job matching
│   ├── main.py                 # FastAPI application
│   ├── requirements.txt        # Python dependencies
│   ├── runtime.txt            # Python version
│   └── ...
│
├── skill-gap-api/              # Skill gap analysis with ROI
│   ├── main.py                 # FastAPI application
│   ├── requirements.txt        # Python dependencies
│   ├── runtime.txt            # Python version
│   └── ...
│
└── chatbot-api/                # Intelligent career assistant
    ├── main.py                 # FastAPI application (entry point)
    ├── app/                    # Application modules
    │   ├── main.py             # Core chatbot logic
    │   ├── intent_classifier.py
    │   ├── skill_extractor.py
    │   └── llm_handler.py
    ├── requirements.txt        # Python dependencies
    ├── runtime.txt            # Python version
    └── ...
```

## 🔧 Services Description

### 1. Resume Parser API
**Purpose:** Extract technical skills from resume files

**Key Features:**
- Supports PDF, DOCX, and TXT file formats
- Pattern-based skill extraction (600+ skills database)
- Automatic user profile creation/update in database
- Categories: Programming languages, frameworks, databases, cloud platforms, tools, soft skills

**Main Endpoints:**
- `POST /api/extract-skills` - Upload resume and extract skills
- `GET /health` - Health check

**Technology Stack:**
- FastAPI
- PyPDF2 (PDF parsing)
- docx2txt (DOCX parsing)
- spaCy (NLP - optional fallback)
- PostgreSQL (user data storage)

---

### 2. Job Recommendation API
**Purpose:** Match users with relevant jobs using semantic similarity

**Key Features:**
- AI-powered matching using SBERT embeddings
- Cosine similarity scoring
- Real-time job recommendations from database
- Filters jobs based on user skills
- Returns top N matches with similarity scores

**Main Endpoints:**
- `POST /api/recommend` - Get personalized job recommendations
- `GET /health` - Health check

**Technology Stack:**
- FastAPI
- Sentence Transformers (SBERT)
- scikit-learn (cosine similarity)
- PostgreSQL (jobs database)
- NumPy

---

### 3. Skill Gap Analysis API
**Purpose:** Analyze skill gaps for high-paying jobs with ROI calculation

**Key Features:**
- Identifies top-paying jobs based on user skills
- Calculates missing skills and priority levels
- ROI calculation (potential salary increase)
- Learning recommendations
- Upskilling difficulty estimation

**Main Endpoints:**
- `POST /api/skill-gap` - Get skill gap analysis for top jobs
- `GET /health` - Health check

**Technology Stack:**
- FastAPI
- Sentence Transformers (SBERT)
- pandas (data processing)
- scikit-learn (similarity matching)
- PostgreSQL (jobs and skills database)

---

### 4. Career Chatbot API
**Purpose:** Intelligent conversational AI for career guidance

**Key Features:**
- Intent classification (job search, skill gap, salary info, career advice)
- Natural language understanding with BART
- Skill extraction from chat messages
- Integration with other APIs (job recommendation, skill gap)
- Context-aware responses using FLAN-T5
- Database query for user-specific information

**Main Endpoints:**
- `POST /api/chat` - Send a chat message and get AI response
- `GET /health` - Health check

**Technology Stack:**
- FastAPI
- Transformers (HuggingFace)
  - BART (intent classification)
  - BERT (NER for skill extraction)
  - FLAN-T5 (response generation)
- PostgreSQL (user and jobs data)

## 🗄️ Database Schema

All services connect to a PostgreSQL database with the following main tables:

### Users Table
```sql
CREATE TABLE users (
    user_id VARCHAR PRIMARY KEY,
    skills TEXT[],
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Jobs Table
```sql
CREATE TABLE jobs (
    job_id VARCHAR PRIMARY KEY,
    job_role VARCHAR NOT NULL,
    company VARCHAR NOT NULL,
    required_skills TEXT[],
    salary_range VARCHAR,
    location VARCHAR,
    job_type VARCHAR,
    experience_level VARCHAR,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## ⚙️ Installation & Setup

### Prerequisites
- Python 3.11+
- PostgreSQL database
- pip package manager

### Environment Variables

Create a `.env` file in each API directory:

```env
# Database Configuration
DATABASE_URL=postgresql://user:password@host:port/database

# For Chatbot API - API Endpoints
JOB_RECOMMENDATION_API=https://your-job-api.onrender.com/api/recommend
SKILL_GAP_API=https://your-skill-gap-api.onrender.com/api/skill-gap

# Frontend URL (optional)
FRONTEND_URL=https://your-frontend.vercel.app
```

### Local Development

1. **Clone the repository**
```bash
git clone <repository-url>
cd deployment
```

2. **Install dependencies for each service**

```bash
# Resume Parser API
cd resume-parser-api
pip install -r requirements.txt

# Job Recommendation API
cd ../job-recommendation-api
pip install -r requirements.txt

# Skill Gap API
cd ../skill-gap-api
pip install -r requirements.txt

# Chatbot API
cd ../chatbot-api
pip install -r requirements.txt
```

3. **Run services individually**

```bash
# Resume Parser API (Port 8000)
cd resume-parser-api
uvicorn main:app --reload --port 8000

# Job Recommendation API (Port 8001)
cd job-recommendation-api
uvicorn main:app --reload --port 8001

# Skill Gap API (Port 8002)
cd skill-gap-api
uvicorn main:app --reload --port 8002

# Chatbot API (Port 8003)
cd chatbot-api
uvicorn main:app --reload --port 8003
```

## 🚀 Deployment

### Deploy to Render.com

Each service can be deployed independently on Render:

1. **Create a new Web Service** on Render
2. **Connect your GitHub repository**
3. **Configure build settings:**
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
4. **Set environment variables** (DATABASE_URL, etc.)
5. **Deploy!**

### Deploy to Heroku/Railway/Fly.io

All services include:
- `requirements.txt` - Python dependencies
- `runtime.txt` - Python version specification
- `Procfile` (in resume-parser-api) - Process configuration

## 📡 API Documentation

After running each service, visit the interactive API documentation:

- **Resume Parser:** `http://localhost:8000/docs`
- **Job Recommendation:** `http://localhost:8001/docs`
- **Skill Gap Analysis:** `http://localhost:8002/docs`
- **Career Chatbot:** `http://localhost:8003/docs`

## 🔗 API Integration Flow

```
User Uploads Resume
       ↓
Resume Parser API → Extracts Skills → Saves to Database
       ↓
Job Recommendation API → Matches Jobs Based on Skills
       ↓
Skill Gap API → Analyzes Missing Skills for Top Jobs
       ↓
Chatbot API → Provides Interactive Career Guidance
```

## 📊 Example Usage

### 1. Extract Skills from Resume
```python
import requests

url = "http://localhost:8000/api/extract-skills"
files = {"file": open("resume.pdf", "rb")}
data = {"uuid": "user123"}

response = requests.post(url, files=files, data=data)
print(response.json())
# Output: {"success": true, "skills": ["python", "django", "react", ...]}
```

### 2. Get Job Recommendations
```python
import requests

url = "http://localhost:8001/api/recommend"
payload = {"user_id": "user123", "top_n": 5}

response = requests.post(url, json=payload)
print(response.json())
# Output: {"recommendations": [{job details with similarity scores}]}
```

### 3. Analyze Skill Gaps
```python
import requests

url = "http://localhost:8002/api/skill-gap"
payload = {"user_id": "user123", "top_n": 10}

response = requests.post(url, json=payload)
print(response.json())
# Output: {"analysis": [{job, missing skills, ROI, priority}]}
```

### 4. Chat with Career Bot
```python
import requests

url = "http://localhost:8003/api/chat"
payload = {
    "user_id": "user123",
    "query": "What jobs match my skills in Python and React?"
}

response = requests.post(url, json=payload)
print(response.json())
# Output: {intent, response, job_recommendations, extracted_skills}
```

## 🛡️ CORS Configuration

All APIs are configured to accept requests from any origin (`allow_origins=["*"]`). For production:

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://your-frontend-domain.com"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## 🧪 Testing

Each service includes test files:

```bash
# Resume Parser API
cd resume-parser-api
python quick_test.py

# Chatbot API
cd chatbot-api
python test_chatbot.py
python verify_deployment.py
```

## 📦 Dependencies Overview

### Common Dependencies
- `fastapi` - Modern web framework
- `uvicorn` - ASGI server
- `psycopg2-binary` - PostgreSQL adapter
- `python-dotenv` - Environment variables

### Service-Specific
- **Resume Parser:** PyPDF2, docx2txt, spaCy
- **Job Recommendation:** sentence-transformers, scikit-learn, numpy, torch
- **Skill Gap:** pandas, sentence-transformers, scikit-learn, torch
- **Chatbot:** transformers, requests, psutil

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License.

## 👥 Authors

Career Velocity Development Team

## 🐛 Known Issues

- Resume Parser: spaCy NER is disabled by default for performance (can be enabled via `ENABLE_SPACY_FALLBACK`)
- Large model downloads required for chatbot-api (~1.5GB)
- Database credentials are hardcoded in some files (should use environment variables)

## 🔮 Future Enhancements

- [ ] Add authentication and rate limiting
- [ ] Implement caching for better performance
- [ ] Add comprehensive unit tests
- [ ] Create Docker containers for each service
- [ ] Add monitoring and logging
- [ ] Implement API versioning
- [ ] Add WebSocket support for real-time chat

## 📞 Support

For issues and questions, please open an issue on GitHub.

---

**Built with ❤️ using FastAPI and AI/ML technologies**
