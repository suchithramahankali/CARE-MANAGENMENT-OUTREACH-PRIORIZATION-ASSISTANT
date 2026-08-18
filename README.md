# Care Management Outreach Prioritization Assistant

The **Care Management Outreach Prioritization Assistant** is a production-style, decision-support machine learning web application. It helps healthcare care managers prioritize patient members for proactive clinical outreach based on predictive risk modeling.

> [!IMPORTANT]
> **Clinical Decision Support Disclaimer:** This application is designed purely to assist care managers. It does **not** autonomously make clinical decisions, change medication therapies, or contact patients. The care manager maintains full control and makes the final outreach/care decisions.

---

## 🚀 Key Features

1. **Upload & Load CSV**: Batch upload patient member datasets (supporting 100+ rows) to run model inferences. Features an interactive column schema validator model.
2. **Real-time Prioritization**: Classifies patients into **Low**, **Medium**, **High**, and **Critical** priority buckets using a trained Logistic Regression model (~90.33% validation accuracy).
3. **SHAP Explainability (XAI)**: Displays patient-specific model feature contributions (SHAP coefficients), explaining *why* the model predicted a specific priority tier (e.g., impact of hospitalizations, care gaps, or SDOH issues).
4. **Outreach Coordination**: Suggests outreach actions and preferred channels (Phone, SMS, Email, Portal) based on patient engagement metrics and risk levels, with a status updating workflow.
5. **Insights Dashboard**: Aggregates statistics including risk tier counts, contact status distributions, average ages, and total care gaps using MongoDB pipelines.
6. **Model Performance Audits**: Includes an evaluation dashboard comparing Logistic Regression against XGBoost, showing precision, recall, and justifying why Logistic Regression was selected (superior Critical recall: **82%** vs. **27%**).

---

## 🛠️ Technology Stack

- **Frontend**: React (Vite), Tailwind CSS, Axios, React Router, Recharts, Lucide React
- **Backend**: Python, FastAPI, PyMongo, Pydantic, python-dotenv
- **Machine Learning**: Pandas, NumPy, Scikit-learn, SHAP, Joblib
- **Database**: MongoDB (Atlas or Local)

---

## 📁 Directory Structure

```text
mlproject/
│
├── ml/                                 # Machine Learning artifacts
│   ├── logistic_regression_model.pkl   # Deployed Logistic Regression model
│   └── preprocessor.pkl                # Pretrained transformer pipeline
│
├── Backend/                            # FastAPI Application
│   ├── main.py                         # Application entrypoint & routers linkage
│   ├── requirements.txt                # Python dependencies
│   ├── .env                            # Environment configurations (ignored in git)
│   └── app/
│       ├── database.py                 # PyMongo client & index setups
│       ├── config.py                   # Dotenv variables loader
│       ├── schemas.py                  # Pydantic validation definitions
│       ├── routes/                     # Modular API endpoints
│       │   ├── members.py              # List & member profile queries
│       │   ├── predictions.py          # Batch CSV & single inference handlers
│       │   ├── outreach.py             # Status & outcome update handlers
│       │   └── dashboard.py            # MongoDB aggregated KPI analytics
│       └── services/
│           ├── explanation.py          # SHAP explainability builder
│           └── outreach.py             # Outreach recommendation engine
│
├── frontend/                           # React Application
│   ├── package.json                    # Node dependencies
│   ├── vite.config.js                  # Proxy configuration
│   ├── tailwind.config.js              # Theme and color settings
│   ├── index.html                      # Layout template with custom fonts
│   └── src/
│       ├── main.jsx                    # React entrypoint
│       ├── index.css                   # Custom scrollbars & glow utilities
│       ├── App.jsx                     # Layout shell, Sidebar, & Routing
│       └── pages/                      # Application pages
│           ├── Dashboard.jsx           # Aggregate Recharts metrics
│           ├── UploadCsv.jsx           # Drag-and-drop CSV validation
│           ├── Predictions.jsx         # Ledger, Drawer profile, & SHAP list
│           ├── ModelPerformance.jsx    # Model audits (LR vs XGBoost)
│           ├── Reports.jsx             # Mock exports panel
│           └── Settings.jsx            # Database pings & system config
```

---

## ⚙️ Setup and Installation

### 1. Prerequisites
- Python 3.10+
- Node.js v18+
- MongoDB (running locally on port `27017` or a MongoDB Atlas URI)

### 2. Database Configuration
Create a `.env` file in the workspace root directory (and `/Backend` directory) with the following values:
```env
MONGODB_URL=mongodb://localhost:27017
DATABASE_NAME=care_management_db
```

### 3. Run Backend API Server
1. Navigate to the `Backend` directory:
   ```bash
   cd Backend
   ```
2. Activate your virtual environment and install dependencies:
   ```bash
   # Windows PowerShell
   ..\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
3. Start the FastAPI uvicorn server:
   ```bash
   python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
   ```
   The backend API will run on `http://127.0.0.1:8000`. You can test it by visiting `http://127.0.0.1:8000/api/health`.

### 4. Run Frontend Development Server
1. Open a new terminal and navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Install Node packages:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your web browser.

---

## 📈 Suggestion for Future Improvements
1. **Model Retraining Pipeline**: Implement a protected admin page to retrain models or upload new pickle weights if the clinical baseline shifts.
2. **Audit Trails & Security**: Add authentication (OAuth2/JWT) and record an audit log whenever a care manager updates outreach records.
3. **Advanced Filter Cohorts**: Allow care managers to save custom filters (e.g., "High-risk Medicare members with diabetes") for quick access.
