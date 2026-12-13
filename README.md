# 🫁 COPD Care AI (PulmoTech)

**An end-to-end web platform that predicts COPD risk from clinical parameters and supports patients with diet plans, doctor search and an assistant interface.**

`Patient inputs → Flask API → Random Forest model → Risk score → Diet plan & doctor finder`

![Python](https://img.shields.io/badge/Python-3.11-blue) ![Flask](https://img.shields.io/badge/Flask-2.3.3-black) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3.0-orange) ![Firebase](https://img.shields.io/badge/Firebase-Auth%20%2B%20Firestore-yellow) ![Render](https://img.shields.io/badge/Deployed%20on-Render-46E3B7)

🔗 **Live Demo:** https://copd-prediction-model-app.onrender.com/
> 💡 Hosted on Render's free tier, so the first load after inactivity can take ~30-50 seconds.

---

## 🩺 What is COPD?

**Chronic Obstructive Pulmonary Disease (COPD)** is a progressive lung disease that blocks airflow and makes breathing difficult. It is often called a "silent" disease because symptoms appear gradually and many people are diagnosed late. Main risk factors include **smoking, occupational exposure to dust/chemicals, air pollution, and genetic factors** such as Alpha-1 Antitrypsin (AAT) deficiency.

Early detection matters, but access to specialised diagnostics (like spirometry) is limited for many people.

---

## 🧠 What is this project?

PulmoTech is an intelligent COPD care ecosystem that puts an early risk-screening tool in the patient's hands. The user enters clinical and lifestyle parameters, a trained **Random Forest** model returns a COPD risk result, and the platform then guides the user towards diet recommendations and nearby pulmonologists.

I worked as the **Backend and Data Lead**, connecting the ML model with a real, deployed user-facing application.

> ⚠️ **Disclaimer:** This project is for **educational and demonstration purposes only**. It is **not a medical device** and does not replace professional diagnosis or medical advice.

---

## ✨ Features

| Capability | Description |
|---|---|
| 🤖 **AI Risk Prediction** | Random Forest model takes 12 clinical/lifestyle inputs and returns a risk class and risk score. |
| 🔐 **User Authentication** | Email/Password sign-up and login with Firebase Authentication; profiles stored in Cloud Firestore. |
| 📊 **Smart Dashboard** | Overview page with quick actions and synced user profile. |
| 🥗 **Diet Plans** | COPD-oriented, anti-inflammatory diet recommendations. |
| 🗺️ **Doctor Search** | Pulmonologist finder with an interactive Leaflet map. |
| 💬 **WhatsApp Assistant Page** | Interface for the assistant for health queries and guided breathing exercises. |
| ❤️ **Health Check Endpoint** | `/health` endpoint used for deployment health checks and uptime monitoring. |

---

## 🏗️ Architecture & Pipeline

```
┌──────────────────────────────────────────────┐
│  Browser (HTML + Tailwind CSS + Vanilla JS)  │
│  → login, dashboard, prediction, diet, maps  │
└───────────────┬───────────────┬──────────────┘
                │               │
                ▼               ▼
┌───────────────────────┐   ┌──────────────────────────┐
│  Firebase Auth        │   │  Flask API (Gunicorn)     │
│  + Cloud Firestore    │   │  → serves pages/assets    │
│  → users & profiles   │   │  → POST /predict          │
└───────────────────────┘   │  → GET /health            │
                            └────────────┬─────────────┘
                                         │ joblib.load()
                                         ▼
                            ┌──────────────────────────┐
                            │  copd_risk_model.pkl      │
                            │  SimpleImputer            │
                            │  → RobustScaler           │
                            │  → RandomForestClassifier │
                            └────────────┬─────────────┘
                                         │
                                         ▼
                            ┌──────────────────────────┐
                            │  JSON response            │
                            │  → prediction, risk_score │
                            │  → result label           │
                            └──────────────────────────┘

Deployment: GitHub → Render (Gunicorn) ← UptimeRobot pings /health
```

---

## 🤖 Machine Learning Model

| Item | Details |
|---|---|
| **Algorithm** | Random Forest Classifier (scikit-learn) |
| **Preprocessing** | `SimpleImputer` (missing values) → `RobustScaler` (outlier-robust scaling) |
| **Task** | Binary classification: COPD present / absent |
| **Serialisation** | `joblib` → `copd_risk_model.pkl` |

### 📥 Input Features (12)

| # | Feature | Meaning |
|---|---|---|
| 1 | `age` | Age of the patient |
| 2 | `bmi` | Body Mass Index |
| 3 | `mmrc` | mMRC breathlessness scale |
| 4 | `packYears` | Smoking history (packs per day × years smoked) |
| 5 | `exacerbations` | Number of flare-ups in the past year |
| 6 | `occupationalExposure` | Exposure to dust/chemicals at work |
| 7 | `fev1Fvc` | FEV1/FVC ratio (airflow obstruction indicator) |
| 8 | `fev1` | Forced Expiratory Volume in 1 second |
| 9 | `oxygen` | Oxygen saturation |
| 10 | `eosinophil` | Eosinophil count |
| 11 | `dlco` | Lung diffusing capacity |
| 12 | `aat` | Alpha-1 Antitrypsin level |

### 📈 Model Performance

> 🔧 **Fill these in with your real numbers from the training notebook before publishing.**

| Metric | Score |
|---|---|
| Accuracy | `XX.XX %` |
| Precision | `XX.XX %` |
| Recall (Sensitivity) | `XX.XX %` |
| F1-Score | `XX.XX %` |
| ROC-AUC | `X.XX` |

**Confusion Matrix** (test set)

|  | Predicted: No COPD | Predicted: COPD |
|---|---|---|
| **Actual: No COPD** | `TN = XX` | `FP = XX` |
| **Actual: COPD** | `FN = XX` | `TP = XX` |

*In a screening context, **recall** (catching real COPD cases, i.e. keeping false negatives low) is the most important metric.*

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| **Backend** | Python, Flask, Flask-CORS, Gunicorn |
| **Machine Learning** | scikit-learn (Random Forest, RobustScaler, SimpleImputer), joblib, NumPy |
| **Frontend** | HTML5, Tailwind CSS (CDN), Vanilla JavaScript, Font Awesome |
| **Maps** | Leaflet.js |
| **Auth & Database** | Firebase Authentication (Email/Password), Cloud Firestore |
| **Deployment** | Render (free tier), `render.yaml`, `Procfile` |
| **Monitoring** | UptimeRobot |

---

## 📁 Project Structure

```
COPD_PREDICTION_MODEL/
└── COPD_front/
    ├── app.py                 # Flask server: serves frontend, loads model, /predict & /health
    ├── copd_risk_model.pkl    # Pre-trained scikit-learn pipeline (~45 MB)
    ├── requirements.txt       # Pinned Python dependencies
    ├── render.yaml            # Render deployment config
    ├── Procfile               # gunicorn app:app --bind 0.0.0.0:$PORT
    ├── index.html             # Landing page
    ├── pages/
    │   ├── login.html         # Firebase login
    │   ├── signup.html        # Firebase sign-up + Firestore profile
    │   ├── dashboard.html     # User overview
    │   ├── prediction.html    # 12-parameter risk assessment form
    │   ├── diet-plan.html     # Diet recommendations
    │   ├── doctor-search.html # Pulmonologist finder (Leaflet map)
    │   ├── doctor-details.html
    │   ├── whatsapp-agent.html
    │   └── settings.html
    ├── js/                    # main, auth, dashboard, prediction, diet, doctor, map, chatbot
    ├── css/                   # style, dashboard, prediction, diet, doctor, chatbot
    └── assets/images/         # Logo, hero and login background images
```

---

## 🔌 API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Serves the landing page (`index.html`). |
| `GET` | `/health` | Health check. Returns `{ "status": "ok", "model_loaded": true }`. |
| `POST` | `/predict` | Accepts the 12 features as JSON and returns the risk prediction. |

**Sample request**

```json
{
  "age": 62, "bmi": 24.5, "mmrc": 2, "packYears": 30,
  "exacerbations": 2, "occupationalExposure": 1,
  "fev1Fvc": 0.62, "fev1": 58, "oxygen": 93,
  "eosinophil": 250, "dlco": 55, "aat": 100
}
```

**Sample response**

```json
{
  "prediction": "1",
  "risk_score": 68.0,
  "result": "High Risk (COPD Detected)"
}
```

> The sample values above are illustrative only.

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.11** (recommended; the pinned packages do not ship wheels for very new versions like 3.14)
- Git

### 1. Clone & set up environment

```bash
git clone https://github.com/prabhattripathi9351/COPD_PREDICTION_MODEL.git
cd COPD_PREDICTION_MODEL/COPD_front
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux
python -m pip install -r requirements.txt
```

### 2. Run locally

```bash
python app.py
```

Open `http://localhost:5000` in your browser.

### 3. Firebase configuration

Authentication uses a Firebase project. Add your own Firebase web config in `pages/login.html`, `pages/signup.html` and `pages/dashboard.html`.

> 💡 `copd_risk_model.pkl` was trained with **scikit-learn 1.3.0**. Keep this version pinned, otherwise the model may fail to load.

### 4. Deploy on Render

1. Push the repo to GitHub.
2. Create a new **Web Service** on Render and set the root directory to `COPD_front`.
3. Build command: `pip install -r requirements.txt`
4. Start command: `gunicorn app:app --bind 0.0.0.0:$PORT`
5. Set the health check path to `/health`.

---

## 🗺️ Roadmap Ideas

- [ ] **IoT & Edge integration:** real-time data from wearables and pulse oximeters for continuous monitoring
- [ ] **Multilingual NLP:** regional language support for non-English speakers
- [ ] **Computer Vision validation:** CNNs on X-Ray/CT scans for dual-validation diagnosis
- [ ] **Federated Learning:** improve the model across hospitals without sharing patient data
- [ ] Model explainability (feature importance / SHAP) on the prediction page
- [ ] Clinical validation on a larger, real-world dataset

---

## 🤝 Contributing

Issues and pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

*Built by Prabhat Tripathi and team as a Technovation 2026 project, with a healthy respect for how serious lung health is. 🫁*
