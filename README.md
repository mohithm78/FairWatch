# ⚖️ FairWatch

### Real-Time AI Bias Monitoring & Fairness Drift Detection System

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![React](https://img.shields.io/badge/React-Frontend-blue)
![AI](https://img.shields.io/badge/AI-Fairness-purple)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Bias%20Detection-orange)

## 📌 Overview

FairWatch is a real-time **AI fairness monitoring system** that detects discrimination **after model deployment** by continuously evaluating live model predictions, tracking fairness drift, and generating plain-English explanations.

Unlike traditional fairness tools that analyze models only before deployment, FairWatch focuses on **continuous production monitoring**, helping organizations identify bias, understand root causes, and take corrective actions before users are affected.

---

# 🌐 Live Demo

Experience FairWatch live:

🔗 https://fair-watch.vercel.app/

Explore the dashboard, monitor fairness metrics, inject bias scenarios, track fairness drift, and view AI-generated explanations in real time.

---

# ✨ Key Features

✅ Real-time AI model fairness monitoring
✅ Detects bias after deployment
✅ Continuous fairness drift tracking
✅ Automated bias detection pipeline
✅ AI-powered root cause explanations
✅ Live alerts for fairness violations
✅ Interactive monitoring dashboard
✅ Production-focused agentic AI workflow
✅ Demo mode for testing biased scenarios

---

# 🛠️ Tech Stack

## Backend

* FastAPI
* SQLAlchemy
* SQLite
* Python

## Bias Detection Engine

* pandas
* numpy
* scipy
* scikit-learn
* fairlearn

## Agentic AI Explainer

* Groq API
* Llama-3.3-70B-Versatile

## Frontend

* React
* Vite
* TailwindCSS
* Recharts

## Alerts

* In-app alerts
* Console webhook logger

---

# 📂 Project Structure

```text
fairwatch/
│
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── routers/
│   │   ├── upload.py
│   │   ├── monitor.py
│   │   ├── reports.py
│   │   └── alerts.py
│   ├── agents/
│   │   ├── bias_detector.py
│   │   ├── drift_agent.py
│   │   └── explainer_agent.py
│   ├── utils/
│   │   └── metrics.py
│   ├── seed.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Upload.jsx
│   │   │   └── Alerts.jsx
│   │   ├── components/
│   │   │   ├── BiasScoreCard.jsx
│   │   │   ├── DriftChart.jsx
│   │   │   ├── AlertBanner.jsx
│   │   │   ├── FairnessTable.jsx
│   │   │   └── ExplainerPanel.jsx
│   │   └── api/
│   │       └── client.js
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

---

# ⚙️ Installation & Setup

## Backend Setup

Navigate to the backend folder:

```bash
cd backend
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Reset database:

```bash
rm -f fairwatch.db
```

Run seed data:

```bash
python seed.py
```

Start backend server:

```bash
uvicorn main:app --reload --port 8000
```

Backend API Documentation:

```
http://localhost:8000/docs
```

---

## Windows PowerShell Setup

```powershell
cd backend

pip install -r requirements.txt

if (Test-Path fairwatch.db) {
    Remove-Item fairwatch.db
}

python seed.py

uvicorn main:app --reload --port 8000
```

---

# 🌐 Frontend Setup

Navigate to frontend:

```bash
cd frontend
```

Install packages:

```bash
npm install
```

Start development server:

```bash
npm run dev
```

Frontend URL:

```
http://localhost:5173
```

---

# 🔑 Groq API Configuration

FairWatch uses Groq LLMs to generate human-readable explanations.

Set environment variable:

```
GROQ_API_KEY
```

Create:

```
backend/.env
```

Add:

```env
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=llama-3.3-70b-versatile
```

PowerShell:

```powershell
$env:GROQ_API_KEY="your_groq_api_key_here"
$env:GROQ_MODEL="llama-3.3-70b-versatile"
```

If the API key is unavailable, FairWatch continues running with fallback explanations.

---

# 🤖 Core Agentic Pipeline

Every request to:

```
POST /api/predict
```

triggers the complete monitoring workflow:

1. Receive and store model predictions.
2. Analyze latest prediction batches.
3. Calculate fairness metrics.
4. Compare demographic groups.
5. Track fairness drift over time.
6. Generate alerts when bias increases.
7. Use AI agents to explain the issue.
8. Provide corrective recommendations.

The dashboard automatically updates monitoring results.

---

# 🔗 API Endpoints

| Endpoint                            | Description            |
| ----------------------------------- | ---------------------- |
| POST /api/upload/dataset            | Upload CSV dataset     |
| POST /api/models/register           | Register ML model      |
| GET /api/models                     | View registered models |
| POST /api/predict                   | Submit predictions     |
| POST /api/demo/inject-bias          | Inject bias scenario   |
| POST /api/demo/reset                | Reset demo             |
| GET /api/reports/{model_id}         | View reports           |
| GET /api/alerts/{model_id}          | View alerts            |
| POST /api/alerts/{alert_id}/resolve | Resolve alert          |

---

# 🌱 Seeder Demo

Run:

```bash
python seed.py
```

The seeder:

* Registers `LoanApprovalModel`
* Creates sample predictions
* Simulates bias scenarios
* Generates fairness reports
* Creates drift history
* Triggers demo alerts

---

# 🎥 Demo Flow (5 Minutes)

Live Demo:

🔗 https://fair-watch.vercel.app/

1. Open dashboard.
2. Show normal fairness status.
3. Click **Inject Bias**.
4. Observe fairness score degradation.
5. Watch drift graph increase.
6. Receive automatic alert.
7. View root cause analysis.
8. Read AI-generated explanation.
9. Reset demo and verify recovery.

---

# 📸 Screenshots

(Add screenshots here)

Example:

```
screenshots/
├── dashboard.png
├── bias_detection.png
└── explanation.png
```

---

# 🚀 Future Improvements

* Cloud deployment
* Real-time streaming data support
* Mobile monitoring application
* Advanced AI recommendations
* Enterprise dashboard
* Multi-model monitoring support

---

# 🤝 Contribution

Contributions, improvements, and suggestions are welcome.

Feel free to open issues or submit pull requests.

---

# 👨‍💻 Author

**Mohith M**

Engineering Student | AI | Embedded Systems | Software Development

GitHub:

https://github.com/mohithm78
