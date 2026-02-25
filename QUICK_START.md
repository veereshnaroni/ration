# 🚀 Quick Start Guide - E-Ration Shop Management System

## 5-Minute Setup

### Step 1: Open Terminal & Start Backend (Terminal 1)
```bash
cd backend
npm install
npm start
# Runs on http://localhost:5000
```

### Step 2: Open Another Terminal & Start Frontend (Terminal 2)
```bash
cd e-ration-app
npm install
npm start
# Opens http://localhost:3000 automatically
```

### Step 3: Start Python AI Module (Terminal 3 - Optional)
```bash
cd ai-module
pip install -r requirements.txt
python api.py
# Runs on http://localhost:5001
```

---

## Login & Test

### Test as Citizen
1. Open http://localhost:3000
2. Select **"🧍 Citizen"** button
3. Enter Aadhaar: **444444444444**
4. Click "Send OTP"
5. Check backend terminal for OTP (appears in console)
6. Enter OTP and login
7. View ration balance, transactions, and alerts

### Test as Shopkeeper
1. Select **"🏬 Shopkeeper"** button
2. Enter Aadhaar: **222222222222**
3. Send OTP, login
4. Distribute ration to citizens
5. View daily sales report

### Test as Admin
1. Select **"👨‍💼 Admin"** button
2. Enter Aadhaar: **111111111111**
3. Send OTP, login
4. View system statistics
5. Check fraud detection alerts
6. Add new shops

---

## File Organization

```
ration shop/
├── README.md                      ⭐ START HERE
├── QUICK_START.md                 ⭐ This file
│
├── e-ration-app/                  React Frontend
│   ├── SETUP_GUIDE.md
│   ├── package.json
│   └── src/
│
├── backend/                       Node.js Backend
│   ├── SETUP_GUIDE.md
│   ├── package.json
│   ├── server.js
│   ├── models/                    MongoDB schemas
│   ├── routes/                    API endpoints
│   ├── middleware/                Auth, validation
│   └── config/                    Fraud detection
│
├── ai-module/                     Python AI/ML
│   ├── SETUP_GUIDE.md
│   ├── fraud_detection.py         ML models
│   ├── api.py                     API wrapper
│   └── requirements.txt
│
└── database/                      Database setup
    ├── schema.sql                 Table definitions
    └── sample_data.sql            Test data
```

---

## Key Components

### Frontend (React)
- **Login.js** - Aadhaar + OTP authentication
- **CitizenDashboard.js** - Balance, transactions, alerts
- **ShopkeeperDashboard.js** - Stock, distributions, reports
- **AdminDashboard.js** - Statistics, fraud alerts, shop management

### Backend (Node.js + Express)
- **Auth Routes** - Login, OTP verification
- **Citizen Routes** - Dashboard, balance, transactions
- **Shopkeeper Routes** - Dashboard, distribution, stock
- **Admin Routes** - Dashboard, shops, fraud alerts

### AI Module (Python)
- **Fraud Detection** - ML models + rule-based scoring
- **Demand Prediction** - Forecast ration requirements
- **Anomaly Detection** - Identify suspicious patterns

---

## Sample Test Data

### Citizen
- Aadhaar: 444444444444
- Name: Ravi Sharma
- Balance: Rice 5kg, Wheat 8kg, Sugar 1kg, Oil 0.5L

### Shopkeeper
- Aadhaar: 222222222222
- Name: Raj Kumar
- Shop: Main Ration Shop

### Admin
- Aadhaar: 111111111111
- Name: Admin User

---

## Common Errors & Fixes

| Error | Solution |
|-------|----------|
| "Cannot connect to localhost:5000" | Start backend: `npm start` in backend folder |
| "CORS error" | Backend CORS is enabled by default |
| "MongoDB connection failed" | Install MongoDB or use MongoDB Atlas |
| "OTP not sending" | Check backend console for OTP in dev mode |
| "Port 3000 in use" | Kill process: `taskkill /PID {pid} /F` |
| "Module not found" | Run `npm install` in respective folder |

---

## Features Overview

### ✅ User Authentication
- Aadhaar-based login
- OTP verification
- Role-based access (Citizen, Shopkeeper, Admin)

### ✅ Digital Distribution
- Real-time ration transactions
- Stock management
- Transaction history tracking

### ✅ AI Fraud Detection
- Decision Tree & Random Forest models
- Risk scoring (0-100)
- Automated alerts for suspicious transactions

### ✅ Demand Prediction
- Forecast ration requirements
- Trend analysis
- Stock optimization recommendations

### ✅ Admin Dashboard
- System statistics
- Fraud management
- Shop operations monitoring

---

## URLs

| Component | URL |
|-----------|-----|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:5000/api |
| AI Module | http://localhost:5001 |
| MongoDB | mongodb://localhost:27017/ration-shop |

---

## API Examples

### Send OTP
```bash
curl -X POST http://localhost:5000/api/auth/send-otp \
  -H "Content-Type: application/json" \
  -d '{"aadhaar":"444444444444","userType":"citizen"}'
```

### Verify OTP
```bash
curl -X POST http://localhost:5000/api/auth/verify-otp \
  -H "Content-Type: application/json" \
  -d '{"aadhaar":"444444444444","otp":"123456","userType":"citizen"}'
```

### Get Citizen Dashboard
```bash
curl -X GET http://localhost:5000/api/citizen/123/dashboard \
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

## Next Steps

1. Read [README.md](README.md) for full documentation
2. Check [Backend SETUP_GUIDE.md](backend/SETUP_GUIDE.md) for backend details
3. Check [Frontend SETUP_GUIDE.md](e-ration-app/SETUP_GUIDE.md) for frontend details
4. Check [AI SETUP_GUIDE.md](ai-module/SETUP_GUIDE.md) for AI module details
5. Explore database schema in [database/schema.sql](database/schema.sql)

---

## Support & Troubleshooting

For detailed setup instructions, see:
- Backend issues → [backend/SETUP_GUIDE.md](backend/SETUP_GUIDE.md)
- Frontend issues → [e-ration-app/SETUP_GUIDE.md](e-ration-app/SETUP_GUIDE.md)
- AI/ML issues → [ai-module/SETUP_GUIDE.md](ai-module/SETUP_GUIDE.md)
- General issues → [README.md](README.md)

---

## Architecture Overview

```
User (Browser)
    ↓
React Frontend (Port 3000)
    ↓ HTTP/REST API
Node.js Backend (Port 5000)
    ↓ Database
MongoDB (Port 27017)
    ↓ ML Requests
Python AI Module (Port 5001)
```

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React.js, Axios, CSS3 |
| **Backend** | Node.js, Express, JWT |
| **Database** | MongoDB (or MySQL) |
| **AI/ML** | Python, Scikit-learn, Pandas |
| **Authentication** | Aadhaar + OTP |
| **Hosting** | Localhost (Development) |

---

## Project Status: ✅ READY TO USE

All components are scaffolded and ready for:
- Local development
- Feature expansion
- Database integration
- AI model training
- Production deployment

---

**Happy Coding! 🚀**

For more details, visit [README.md](README.md)

