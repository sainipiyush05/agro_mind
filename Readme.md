# 🌾 AgroWare - AI-Powered Smart Agriculture Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104.0-009688.svg?logo=fastapi)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18.0+-61DAFB.svg?logo=react)](https://reactjs.org/)

> Empowering farmers through intelligent technology - A comprehensive AI-driven agricultural assistance platform providing end-to-end support from crop selection to market sale.

![AgroWare Banner](https://via.placeholder.com/1200x400/2E7D32/FFFFFF?text=AgroMind+-+Smart+Agriculture+Platform)

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [API Documentation](#api-documentation)
- [Machine Learning Models](#machine-learning-models)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## 🌟 Overview

AgroMind is an innovative digital platform designed to address critical challenges faced by farmers worldwide. Leveraging cutting-edge AI, machine learning, and real-time data analytics, AgroMind provides:

- 🌱 **Intelligent Crop Recommendations** based on soil, weather, and market conditions
- 🔬 **AI-Powered Disease Detection** using computer vision
- ⛅ **Weather Intelligence** with crop-specific alerts and forecasts
- 💬 **Multilingual AI Chatbot** for 24/7 farmer assistance
- 🛒 **Direct Marketplace** connecting farmers with buyers
- 📊 **Analytics Dashboard** for data-driven decision making

### Problem Statement

Farmers globally face:
- Unpredictable weather patterns and climate change impacts
- Limited access to scientific agricultural knowledge
- Delayed disease detection leading to 20-40% yield loss
- Market exploitation by intermediaries
- Language and technology barriers

**AgroMind addresses these challenges through an integrated, accessible, AI-driven platform.**

## ✨ Features

### 🎯 Core Capabilities

#### 1. **Smart Crop Recommendation Engine**
- Multi-parameter analysis (soil type, pH, temperature, rainfall, humidity)
- Location-based suggestions with confidence scores
- Market demand integration
- Alternative crop suggestions
- Expected yield predictions

#### 2. **Disease Detection System**
- CNN-based image classification (90%+ accuracy)
- Support for 30+ common crop diseases
- Severity assessment
- Treatment recommendations (chemical & organic)
- Preventive measures guidance

#### 3. **Weather Intelligence**
- Hyperlocal 7-14 day forecasts
- Crop-specific risk alerts
- Irrigation scheduling recommendations
- Extreme weather warnings
- Historical weather pattern analysis

#### 4. **AI Agricultural Assistant**
- Natural language processing in 5+ regional languages
- Voice input/output support
- Context-aware responses
- Farming best practices knowledge base
- 24/7 availability

#### 5. **Digital Marketplace**
- Direct farmer-to-buyer connections
- Real-time price discovery
- Quality certification support
- Logistics coordination
- Transparent transactions

#### 6. **Analytics & Insights**
- Yield tracking and forecasting
- Resource utilization analytics
- Cost-benefit analysis
- Performance benchmarking
- Customizable reports

## 🛠 Tech Stack

### Frontend
- **Framework:** React 18+ with Next.js
- **State Management:** Redux Toolkit, Context API
- **Styling:** Tailwind CSS
- **UI Components:** Headless UI, Radix UI
- **Data Visualization:** Recharts, D3.js
- **API Client:** Axios
- **Deployment:** Vercel

### Backend
- **Framework:** FastAPI (Python 3.9+)
- **Web Server:** Uvicorn
- **API Documentation:** OpenAPI/Swagger
- **Authentication:** JWT tokens
- **File Upload:** Python Multipart
- **Deployment:** Railway

### Database & Caching
- **Primary Database:** PostgreSQL 14+
- **ORM:** SQLAlchemy 2.0
- **Caching:** Redis
- **Database Migrations:** Alembic

### Machine Learning
- **Deep Learning:** TensorFlow 2.x, Keras
- **Classical ML:** Scikit-learn, XGBoost
- **Image Processing:** OpenCV, Pillow
- **Model Serving:** TensorFlow Serving
- **Data Processing:** Pandas, NumPy

### DevOps & Tools
- **Containerization:** Docker
- **CI/CD:** GitHub Actions
- **Monitoring:** Sentry, Prometheus
- **Logging:** Loguru
- **Testing:** Pytest, Jest
- **Version Control:** Git, GitHub

### External APIs
- **Weather Data:** OpenWeatherMap API
- **Maps & Location:** Google Maps API
- **SMS/Notifications:** Twilio
- **Payment Gateway:** Razorpay/Stripe

## 📁 Project Structure

```
agroware/
│
├── frontend/                          # React frontend application
│   ├── public/
│   │   ├── images/
│   │   ├── icons/
│   │   └── manifest.json
│   │
│   ├── src/
│   │   ├── components/               # Reusable UI components
│   │   │   ├── common/
│   │   │   │   ├── Header.jsx
│   │   │   │   ├── Footer.jsx
│   │   │   │   ├── Sidebar.jsx
│   │   │   │   └── LoadingSpinner.jsx
│   │   │   │
│   │   │   ├── crop/
│   │   │   │   ├── CropRecommendation.jsx
│   │   │   │   ├── CropDetails.jsx
│   │   │   │   └── CropCalendar.jsx
│   │   │   │
│   │   │   ├── disease/
│   │   │   │   ├── ImageUpload.jsx
│   │   │   │   ├── DiseaseResult.jsx
│   │   │   │   └── TreatmentInfo.jsx
│   │   │   │
│   │   │   ├── weather/
│   │   │   │   ├── WeatherCard.jsx
│   │   │   │   ├── WeatherForecast.jsx
│   │   │   │   └── AlertNotification.jsx
│   │   │   │
│   │   │   ├── marketplace/
│   │   │   │   ├── ProductListing.jsx
│   │   │   │   ├── ProductCard.jsx
│   │   │   │   └── OrderManagement.jsx
│   │   │   │
│   │   │   └── chatbot/
│   │   │       ├── ChatInterface.jsx
│   │   │       ├── MessageBubble.jsx
│   │   │       └── VoiceInput.jsx
│   │   │
│   │   ├── pages/                    # Page components
│   │   │   ├── Home.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── CropRecommendation.jsx
│   │   │   ├── DiseaseDetection.jsx
│   │   │   ├── Weather.jsx
│   │   │   ├── Marketplace.jsx
│   │   │   ├── Profile.jsx
│   │   │   └── Analytics.jsx
│   │   │
│   │   ├── redux/                    # State management
│   │   │   ├── store.js
│   │   │   ├── slices/
│   │   │   │   ├── authSlice.js
│   │   │   │   ├── cropSlice.js
│   │   │   │   ├── weatherSlice.js
│   │   │   │   └── marketplaceSlice.js
│   │   │   └── middleware/
│   │   │
│   │   ├── services/                 # API integration
│   │   │   ├── api.js
│   │   │   ├── cropService.js
│   │   │   ├── diseaseService.js
│   │   │   ├── weatherService.js
│   │   │   └── marketplaceService.js
│   │   │
│   │   ├── utils/                    # Utility functions
│   │   │   ├── validators.js
│   │   │   ├── formatters.js
│   │   │   └── constants.js
│   │   │
│   │   ├── hooks/                    # Custom React hooks
│   │   │   ├── useAuth.js
│   │   │   ├── useGeolocation.js
│   │   │   └── useDebounce.js
│   │   │
│   │   ├── styles/                   # Global styles
│   │   │   ├── globals.css
│   │   │   └── tailwind.css
│   │   │
│   │   ├── App.jsx
│   │   └── index.jsx
│   │
│   ├── package.json
│   ├── tailwind.config.js
│   ├── next.config.js
│   └── .env.local
│
├── backend/                           # FastAPI backend
│   ├── app/
│   │   ├── main.py                   # Application entry point
│   │   ├── __init__.py
│   │   │
│   │   ├── routers/                  # API route handlers
│   │   │   ├── __init__.py
│   │   │   ├── crop_recommendation.py
│   │   │   ├── disease_detection.py
│   │   │   ├── weather.py
│   │   │   ├── marketplace.py
│   │   │   ├── user_management.py
│   │   │   ├── analytics.py
│   │   │   └── notifications.py
│   │   │
│   │   ├── services/                 # Business logic layer
│   │   │   ├── __init__.py
│   │   │   ├── ml_service.py
│   │   │   ├── weather_service.py
│   │   │   ├── notification_service.py
│   │   │   ├── marketplace_service.py
│   │   │   └── analytics_service.py
│   │   │
│   │   ├── models/                   # Database models
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   ├── crop.py
│   │   │   ├── disease.py
│   │   │   ├── transaction.py
│   │   │   ├── weather_alert.py
│   │   │   └── analytics.py
│   │   │
│   │   ├── schemas/                  # Pydantic schemas
│   │   │   ├── __init__.py
│   │   │   ├── crop_schema.py
│   │   │   ├── disease_schema.py
│   │   │   ├── user_schema.py
│   │   │   ├── weather_schema.py
│   │   │   └── marketplace_schema.py
│   │   │
│   │   ├── core/                     # Core configurations
│   │   │   ├── __init__.py
│   │   │   ├── config.py             # Environment config
│   │   │   ├── security.py           # Auth & security
│   │   │   ├── dependencies.py       # FastAPI dependencies
│   │   │   └── exceptions.py         # Custom exceptions
│   │   │
│   │   ├── db/                       # Database configuration
│   │   │   ├── __init__.py
│   │   │   ├── database.py           # DB connection
│   │   │   ├── migrations/           # Alembic migrations
│   │   │   └── seeds/                # Seed data
│   │   │
│   │   └── utils/                    # Utility functions
│   │       ├── __init__.py
│   │       ├── image_processing.py
│   │       ├── validators.py
│   │       ├── email.py
│   │       └── file_upload.py
│   │
│   ├── ml_models/                    # Trained ML models
│   │   ├── crop_recommender.pkl
│   │   ├── disease_classifier.h5
│   │   ├── yield_predictor.pkl
│   │   ├── feature_scaler.pkl
│   │   ├── label_encoder.pkl
│   │   └── model_configs/
│   │       ├── disease_classes.json
│   │       └── crop_data.json
│   │
│   ├── tests/                        # Test suite
│   │   ├── __init__.py
│   │   ├── conftest.py
│   │   ├── test_routes/
│   │   │   ├── test_crop_routes.py
│   │   │   ├── test_disease_routes.py
│   │   │   └── test_user_routes.py
│   │   ├── test_services/
│   │   │   ├── test_ml_service.py
│   │   │   └── test_weather_service.py
│   │   └── test_utils/
│   │
│   ├── scripts/                      # Utility scripts
│   │   ├── train_models.py
│   │   ├── seed_database.py
│   │   └── backup_db.py
│   │
│   ├── requirements.txt              # Python dependencies
│   ├── Dockerfile                    # Docker configuration
│   ├── railway.json                  # Railway deployment config
│   ├── alembic.ini                   # Database migration config
│   ├── pytest.ini                    # Test configuration
│   └── .env.example
│
├── chatbot/                           # Separate chatbot microservice
│   ├── app/
│   │   ├── main.py
│   │   ├── nlp_engine.py
│   │   ├── intent_classifier.py
│   │   ├── response_generator.py
│   │   └── language_models/
│   │
│   ├── requirements.txt
│   └── Dockerfile
│
├── ml_training/                       # ML model training notebooks
│   ├── notebooks/
│   │   ├── 01_crop_recommendation.ipynb
│   │   ├── 02_disease_detection.ipynb
│   │   ├── 03_yield_prediction.ipynb
│   │   └── 04_model_evaluation.ipynb
│   │
│   ├── data/                         # Training datasets
│   │   ├── raw/
│   │   ├── processed/
│   │   └── augmented/
│   │
│   └── scripts/
│       ├── data_preprocessing.py
│       ├── model_training.py
│       └── model_export.py
│
├── docs/                              # Documentation
│   ├── API.md
│   ├── DEPLOYMENT.md
│   ├── ARCHITECTURE.md
│   ├── ML_MODELS.md
│   └── USER_GUIDE.md
│
├── .github/                           # GitHub specific files
│   ├── workflows/
│   │   ├── frontend-ci.yml
│   │   ├── backend-ci.yml
│   │   └── deploy.yml
│   │
│   └── ISSUE_TEMPLATE/
│
├── docker-compose.yml                 # Multi-container orchestration
├── .gitignore
├── LICENSE
└── README.md
```

## 🚀 Installation

### Prerequisites

- **Node.js** 16+ and npm/yarn
- **Python** 3.9+
- **PostgreSQL** 14+
- **Redis** 6+
- **Git**

### Backend Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/agromind.git
cd agromind/backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Setup environment variables
cp .env.example .env
# Edit .env with your configuration

# Run database migrations
alembic upgrade head

# Seed initial data (optional)
python scripts/seed_database.py

# Start the development server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend Setup

```bash
# Navigate to frontend directory
cd ../frontend

# Install dependencies
npm install
# or
yarn install

# Setup environment variables
cp .env.local.example .env.local
# Edit .env.local with your API endpoints

# Start development server
npm run dev
# or
yarn dev
```

### Using Docker (Recommended)

```bash
# From project root
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## 💻 Usage

### Access the Application

- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:8000
- **API Documentation:** http://localhost:8000/api/docs
- **ReDoc:** http://localhost:8000/api/redoc

### Quick Start Guide

1. **Register/Login** to create your farmer profile
2. **Complete Profile** with farm location and soil details
3. **Get Crop Recommendations** based on your conditions
4. **Upload Crop Images** for disease detection
5. **Check Weather Forecasts** and set up alerts
6. **Browse Marketplace** to list or buy products
7. **Chat with AI Assistant** for instant farming guidance

## 📚 API Documentation

### Main Endpoints

#### Crop Recommendation
```http
POST /api/v1/crops/recommend
Content-Type: application/json

{
  "temperature": 28.5,
  "humidity": 65,
  "rainfall": 800,
  "soil_type": "Loamy",
  "ph_level": 6.5,
  "location": {
    "latitude": 28.6139,
    "longitude": 77.2090
  }
}
```

#### Disease Detection
```http
POST /api/v1/diseases/detect
Content-Type: multipart/form-data

file: <image_file>
crop_type: "Tomato"
```

#### Weather Forecast
```http
GET /api/v1/weather/forecast?latitude=28.6139&longitude=77.2090&days=7
```

For complete API documentation, visit `/api/docs` when running the backend.

## 🤖 Machine Learning Models

### 1. Crop Recommendation Model
- **Algorithm:** Random Forest Classifier
- **Features:** Temperature, Humidity, Rainfall, Soil Type, pH, Location
- **Accuracy:** 87.3%
- **Dataset:** 10,000+ agricultural records

### 2. Disease Detection Model
- **Architecture:** ResNet50 (Transfer Learning)
- **Input:** 224x224 RGB images
- **Classes:** 38 disease types + Healthy
- **Accuracy:** 92.1%
- **Dataset:** PlantVillage + Custom dataset (50,000+ images)

### 3. Yield Prediction Model
- **Algorithm:** XGBoost Regressor
- **Features:** Crop type, Weather, Soil, Historical yield
- **R² Score:** 0.84

### Training Your Own Models

```bash
cd ml_training

# Install dependencies
pip install -r requirements.txt

# Run training notebooks
jupyter notebook notebooks/

# Or use training scripts
python scripts/model_training.py --model crop_recommendation
python scripts/model_training.py --model disease_detection
```

## 🌐 Deployment

### Frontend (Vercel)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
cd frontend
vercel --prod
```

### Backend (Railway)

1. Connect your GitHub repository to Railway
2. Configure environment variables
3. Deploy automatically on push to main branch

Or use Railway CLI:
```bash
# Install Railway CLI
npm i -g @railway/cli

# Login and deploy
railway login
railway up
```

### Database (Railway PostgreSQL)

```bash
# Provision PostgreSQL addon in Railway
railway add

# Run migrations
railway run alembic upgrade head
```

### Environment Variables

**Backend (.env)**
```env
DATABASE_URL=postgresql://user:password@host:5432/agromind
REDIS_URL=redis://localhost:6379
SECRET_KEY=your-secret-key
OPENWEATHER_API_KEY=your-api-key
GOOGLE_MAPS_API_KEY=your-api-key
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
```

**Frontend (.env.local)**
```env
NEXT_PUBLIC_API_URL=https://your-backend-url.railway.app
NEXT_PUBLIC_GOOGLE_MAPS_KEY=your-api-key
```

## 🧪 Testing

### Backend Tests
```bash
cd backend

# Run all tests
pytest

# Run with coverage
pytest --cov=app --cov-report=html

# Run specific test file
pytest tests/test_routes/test_crop_routes.py -v
```

### Frontend Tests
```bash
cd frontend

# Run tests
npm test

# Run with coverage
npm test -- --coverage

# E2E tests
npm run test:e2e
```

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/AmazingFeature`)
3. **Commit your changes** (`git commit -m 'Add some AmazingFeature'`)
4. **Push to the branch** (`git push origin feature/AmazingFeature`)
5. **Open a Pull Request**

### Coding Standards

- Follow PEP 8 for Python code
- Use ESLint/Prettier for JavaScript/React
- Write descriptive commit messages
- Add tests for new features
- Update documentation

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🏆 Acknowledgments

- **SRM University, KTR** for academic support
- **PlantVillage** for disease detection dataset
- **OpenWeatherMap** for weather API
- **FastAPI** and **React** communities

## 📞 Contact

**Soubhik Sadhu**
- GitHub: [@yourusername](https://github.com/yourusername)
- Email: XXXX@gmail.com
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)

**Project Link:** [https://github.com/yourusername/agromind](https://github.com/yourusername/agromind)

---

<p align="center">
  <b>⭐ Star this repository if you find it helpful!</b><br>
  Made with ❤️ for farmers worldwide
</p>

---

## 🗺 Roadmap

- [x] Core ML models implementation
- [x] Basic CRUD operations
- [x] Disease detection system
- [ ] Mobile application (React Native)
- [ ] IoT sensor integration
- [ ] Blockchain for supply chain
- [ ] Advanced analytics dashboard
- [ ] Multi-tenancy support
- [ ] Offline mode capability
- [ ] Integration with government schemes

## 📊 Project Status

![GitHub issues](https://img.shields.io/github/issues/yourusername/agromind)
![GitHub pull requests](https://img.shields.io/github/issues-pr/yourusername/agromind)
![GitHub stars](https://img.shields.io/github/stars/yourusername/agromind)
![GitHub forks](https://img.shields.io/github/forks/yourusername/agromind)

**Current Version:** 1.0.0  
**Status:** Active Development  
**Last Updated:** January 2026
