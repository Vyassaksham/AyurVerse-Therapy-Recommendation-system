# AyurVerse — Smart Ayurvedic Therapy Recommendation & Scheduling

<p align="center">
  <strong>An AI-assisted Ayurvedic therapy recommendation and appointment management platform.</strong>
  <br />
  Bringing together a React web application, Node.js API, and Python machine-learning service.
</p>

<p align="center">
  <a href="https://github.com/Vyassaksham/AyurVerse-Therapy-Recommendation-system"><img src="https://img.shields.io/badge/Project-AyurVerse-236b55?style=for-the-badge" alt="AyurVerse" /></a>
  <img src="https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=20232A" alt="React" />
  <img src="https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/ML-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#api-reference">API</a>
</p>

---

## Overview

**AyurVerse** is a full-stack platform designed to make Ayurvedic therapy discovery and scheduling easier for patients and practitioners. It combines a role-based web application with appointment workflows, notifications, Google sign-in, and a machine-learning service that returns therapy suggestions from user-provided wellness information.

The repository is split into three independently runnable parts:

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React | Landing page, registration, login, patient and practitioner dashboards |
| Backend | Node.js, Express, Sequelize | Authentication, role checks, schedules, user data, notifications and API orchestration |
| ML service | Python, FastAPI, scikit-learn | Input validation and trained-model therapy prediction |
| Database | MySQL | User and appointment/schedule persistence |
| Integrations | Google OAuth, Cloudinary, Twilio, SendGrid | Sign-in, media storage and notifications |

## Features

### Patient experience
- Patient registration and login.
- Patient dashboard and schedule overview.
- Browse available appointment slots and book sessions.
- Request appointment rescheduling or cancellation.
- Submit wellness information for a therapy recommendation.

### Practitioner experience
- Separate practitioner login and dashboard.
- Practitioner profile and verification workflows.
- Create and manage appointment slots.
- Review patient schedules and reschedule requests.
- Mark completed appointments.

### AI-assisted therapy recommendations
- FastAPI service separated from the Express API.
- Random Forest classification pipeline built with scikit-learn.
- Numeric and categorical preprocessing.
- Input validation for age, gender, health concern, lifestyle, stress level and severity.
- Structured therapy name and description returned to the application.

### Platform and integrations
- JWT-based authentication and role-based middleware.
- Google OAuth integration through Passport.
- MySQL access through Sequelize.
- Cloudinary integration for media.
- Reminder and completion jobs.
- SMS and email notification integrations through Twilio and SendGrid.
- Floating Botpress chatbot on the frontend.

## Architecture

The application uses a three-service structure: React frontend → Express backend → FastAPI ML service. The Express API also connects to MySQL and external authentication/notification providers.

<p align="center">
  <a href="https://gitdiagram.com/vyassaksham/ayurverse-therapy-recommendation-system?utm_source=readme&utm_medium=picture">
    <img src="https://gitdiagram.com/vyassaksham/ayurverse-therapy-recommendation-system/diagram.png" alt="AyurVerse system architecture diagram" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://gitdiagram.com/vyassaksham/ayurverse-therapy-recommendation-system?utm_source=readme&utm_medium=badge">
    View interactive repository diagram
  </a>
</p>

## Screenshots

The following application snapshots are stored in `frontend/public`.

| Application output 1 | Application output 2 |
|---|---|
| ![AyurVerse application screenshot 1](frontend/public/1.png) | ![AyurVerse application screenshot 2](frontend/public/2.png) |

| Application output 3 | Application output 4 |
|---|---|
| ![AyurVerse application screenshot 3](frontend/public/3.png) | ![AyurVerse application screenshot 4](frontend/public/4.png) |

<p align="center">
  <img src="frontend/public/5.png" alt="AyurVerse application screenshot 5" width="80%" />
</p>

## Technology stack

**Frontend**
- React 18
- React Router
- CSS
- Chart.js and React Chart.js
- React Big Calendar and React Calendar

**Backend**
- Node.js and Express
- Sequelize ORM and MySQL2
- JWT and Passport.js
- Google OAuth 2.0
- Cloudinary
- Twilio, Nodemailer and SendGrid
- node-cron

**Machine learning**
- Python
- FastAPI and Uvicorn
- Pandas and NumPy
- scikit-learn
- Joblib

## Repository structure

```text
AyurVerse-Therapy-Recommendation-system/
├── README.md
├── package.json
├── style.css
├── Backend/
│   ├── package.json
│   ├── .env.example
│   ├── server.js
│   ├── testLogin.js
│   ├── config/
│   │   ├── cloudinary.js
│   │   ├── db.js
│   │   ├── email.js
│   │   ├── googleStrategy.js
│   │   └── twilio.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── mlController.js
│   │   ├── practitionerController.js
│   │   ├── scheduleController.js
│   │   └── userController.js
│   ├── jobs/
│   │   ├── completionJob.js
│   │   └── reminderJob.js
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   └── roleMiddleware.js
│   ├── ml/
│   │   └── predict_therapy.py
│   ├── models/
│   │   ├── index.js
│   │   ├── schedule.js
│   │   └── users.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── mlRoutes.js
│   │   ├── notificationRoutes.js
│   │   ├── oauthRoutes.js
│   │   ├── practitionerRoutes.js
│   │   ├── scheduleRoutes.js
│   │   └── userRoutes.js
│   └── services/
│       └── notificationService.js
├── frontend/
│   ├── package.json
│   ├── .env.example
│   ├── public/
│   │   ├── index.html
│   │   ├── manifest.json
│   │   ├── 1.png ... 5.png
│   │   └── ...
│   └── src/
│       ├── App.js
│       ├── components/
│       ├── hooks/
│       ├── pages/
│       ├── styles/
│       └── assets/
└── ml_model/
    ├── app.py
    ├── requirements.txt
    ├── artifacts/
    │   ├── model_metadata.json
    │   └── therapy_model.joblib
    ├── data/
    │   └── therapy_dataset.csv
    └── src/
        ├── predict.py
        ├── preprocessing.py
        ├── therapy_rules.py
        └── train.py
```

## Getting started

Run the frontend, backend and ML service in separate terminals. You need Node.js, npm, Python and a MySQL instance.

### 1. Clone the repository

```bash
git clone https://github.com/Vyassaksham/AyurVerse-Therapy-Recommendation-system.git
cd AyurVerse-Therapy-Recommendation-system
```

### 2. Configure the backend

```bash
cd Backend
npm install
```

Copy `Backend/.env.example` to `Backend/.env` and configure the values for your environment:

```env
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
ML_API_URL=http://127.0.0.1:8000

DB_HOST=localhost
DB_PORT=3306
DB_NAME=your_database
DB_USER=your_mysql_user
DB_PASSWORD=your_mysql_password

JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=1d
SESSION_SECRET=replace_with_a_long_random_secret

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_CALLBACK_URL=http://localhost:5000/api/auth/callback

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=

SENDGRID_API_KEY=
EMAIL_FROM=
HPRID_ACCESS_TOKEN=
```

Start the API:

```bash
npm run dev
```

The backend defaults to `http://localhost:5000`. Check `http://localhost:5000/health` to verify that the server is responding. A successful health response does not by itself verify the database or third-party integrations.

### 3. Configure and run the ML service

Open a new terminal from the repository root:

```bash
cd ml_model
python -m venv .venv
```

Activate the virtual environment:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install dependencies and start FastAPI:

```bash
pip install -r requirements.txt
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

The API is available at `http://127.0.0.1:8000`. Interactive API documentation is available at `http://127.0.0.1:8000/docs`.

The repository includes a trained model artifact at `ml_model/artifacts/therapy_model.joblib`. To retrain it using the included dataset:

```bash
python src/train.py
```

### 4. Configure and run the frontend

Open another terminal from the repository root:

```bash
cd frontend
npm install
```

Copy `frontend/.env.example` to `frontend/.env`:

```env
REACT_APP_API_URL=http://localhost:5000
```

Start the React development server:

```bash
npm start
```

The frontend runs at `http://localhost:3000`.

> Keep the three services running while testing the complete application. Set `ML_API_URL` in the backend to the reachable FastAPI service URL.

## API reference

The backend is mounted under the following route prefixes:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Log in |
| GET | `/api/auth/me` | Get the authenticated user |
| GET | `/api/auth/google` | Start Google OAuth |
| GET | `/api/auth/callback` | Google OAuth callback |
| POST | `/api/ml/predict` | Request a therapy prediction (authenticated) |
| GET | `/api/practitioners/` | List practitioners |
| GET | `/api/schedules/available` | Get available slots |
| GET | `/api/schedules/time-slots` | Get configured time slots |
| POST | `/api/schedules/book` | Book an appointment (patient) |
| GET | `/api/schedules/patient` | Get patient schedules (patient) |
| GET | `/api/schedules/practitioner` | Get practitioner schedules (practitioner) |

Additional schedule, practitioner verification, user and notification routes are implemented under their respective route files in `Backend/routes`. Protected routes require the authentication and, where applicable, role middleware.

### ML prediction input

The FastAPI `POST /predict` endpoint accepts a JSON object with the following fields:

```json
{
  "age": 30,
  "gender": "Female",
  "disease": "Stress",
  "lifestyle": "Moderate",
  "stressLevel": "Medium",
  "severityScore": 5
}
```

Use an integer for `age` (18–100) and `severityScore` (1–10). The allowed values for gender are `Male` and `Female`; lifestyle is `Active`, `Moderate` or `Sedentary`; stress level is `Low`, `Medium` or `High`. The disease field must match one of the supported conditions in the ML preprocessing code.

## Configuration and security

- Do not commit `.env` files, API keys, OAuth secrets, database passwords or tokens.
- Use strong, unique values for `JWT_SECRET` and `SESSION_SECRET`.
- Configure OAuth callback URLs and frontend CORS origins for the environment where you deploy.
- Use HTTPS for deployed services and restrict access to sensitive notification and verification endpoints.
- The frontend's `REACT_APP_*` variables are embedded in the browser build; never put private credentials in them.
- If a credential has ever been committed to Git, rotate it. Removing it from a later commit does not remove it from Git history.

## Important note

AyurVerse is an academic/software project. Therapy predictions are generated from the included dataset and model and are **not a medical diagnosis or a substitute for professional medical advice**. The model and mappings are not presented as clinically validated. Any therapy decision must be independently assessed by a qualified Ayurvedic practitioner.

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-change`.
3. Commit your changes with a clear message.
4. Push the branch and open a pull request describing the change.

## License

No license file is currently included in this repository. Unless a license is added, standard copyright restrictions apply; do not assume the code is open for reuse or redistribution.

---

<p align="center">
  Built as <strong>AyurVerse</strong> — Smart Ayurvedic Therapy Recommendation & Scheduling.
</p>
