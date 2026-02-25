# 🏪 E-Ration Shop Management System

A comprehensive web-based AI-enabled system for managing ration distribution digitally, preventing fraud, and ensuring transparent operations.

## 📋 Project Overview

This system connects:
- **Citizens/Ration Card Holders** - Check balance, view history, get alerts
- **Shop Owners/Shopkeepers** - Verify users, distribute ration, generate reports
- **Government Admins** - Monitor distribution, detect fraud, manage shops

### Key Features
✅ **Digital Distribution** - Paperless ration transactions  
✅ **Fraud Detection AI** - ML-based anomaly detection  
✅ **Real-time Alerts** - Suspicious activity notifications  
✅ **Demand Prediction** - Optimize stock management  
✅ **Multi-user Dashboard** - Role-based access control  

---

## 🏗️ Project Architecture

```
┌─────────────────────────────────────────────────────────┐
│           Frontend (React.js - Port 3000)               │
│    (Login, Citizen Dashboard, Shopkeeper, Admin)        │
└─────────────────┬───────────────────────────────────────┘
                  │
                  │ HTTP/REST API
                  │
┌─────────────────▼───────────────────────────────────────┐
│         Backend (Node.js/Express - Port 5000)            │
│   (/api/auth, /api/citizen, /api/shopkeeper, /api/admin)│
└─────────────────┬───────────────────────────────────────┘
                  │
        ┌─────────┴──────────┐
        │                    │
    ┌───▼────────────┐   ┌──▼──────────────┐
    │   MongoDB      │   │  AI/ML Module   │
    │   Database     │   │  (Python)       │
    └────────────────┘   │  - Fraud        │
                         │  - Prediction   │
                         └─────────────────┘
```

---

## 📁 Project Structure

```
ration shop/
├── e-ration-app/                 # React Frontend
│   ├── src/
│   │   ├── components/            # React components
│   │   │   ├── Login.js
│   │   │   ├── CitizenDashboard.js
│   │   │   ├── ShopkeeperDashboard.js
│   │   │   └── AdminDashboard.js
│   │   ├── services/              # API services
│   │   │   └── api.js
│   │   ├── styles/                # CSS styles
│   │   │   ├── Login.css
│   │   │   └── Dashboard.css
│   │   ├── utils/                 # Helper functions
│   │   │   └── helpers.js
│   │   └── App.js
│   └── package.json
├── backend/                       # Node.js Backend
│   ├── models/                    # MongoDB schemas
│   │   ├── User.js
│   │   ├── Transaction.js
│   │   ├── Shop.js
│   │   └── RationBalance.js
│   ├── routes/                    # API routes
│   │   ├── auth.routes.js
│   │   ├── citizen.routes.js
│   │   ├── shopkeeper.routes.js
│   │   └── admin.routes.js
│   ├── middleware/                # Express middleware
│   │   └── auth.js
│   ├── config/
│   │   └── fraudDetection.js      # Fraud detection logic
│   ├── server.js                  # Main server file
│   ├── package.json
│   └── .env
├── ai-module/                     # Python AI/ML
│   ├── fraud_detection.py         # ML models
│   ├── api.py                     # AI API wrapper
│   └── requirements.txt
└── database/                      # Database files
    ├── schema.sql                 # Table definitions
    └── sample_data.sql            # Test data
```

---

## 🚀 Quick Start Guide

### Prerequisites
- Node.js v14+ and npm
- Python 3.7+
- MongoDB
- Git

### Step 1: Clone & Setup Frontend

```bash
cd "c:\Users\naroo\OneDrive\Desktop\ration shop\e-ration-app"
npm install
npm start
# Frontend runs on http://localhost:3000
```

### Step 2: Setup Backend

```bash
cd "..\backend"
npm install
npm start
# Backend runs on http://localhost:5000
```

### Step 3: Setup AI Module

```bash
cd "..\ai-module"
pip install -r requirements.txt
python api.py
```

### Step 4: Setup Database

```bash
# Connect to MongoDB
# Create database: ration-shop

# Or use MySQL:
mysql -u root -p < database\schema.sql
mysql -u root -p < database\sample_data.sql
```

---

## 🔐 Authentication

### User Types
1. **Citizen** - Aadhaar + OTP
2. **Shopkeeper** - Aadhaar + OTP + Assigned to shop
3. **Admin** - Aadhaar + OTP + Admin privileges

### Sample Test Credentials
```
Aadhaar: 444444444444 (Citizen)
Aadhaar: 222222222222 (Shopkeeper)
Aadhaar: 111111111111 (Admin)

OTP: Generate via SMS (Dev mode shows OTP in console)
```

---

## 📊 Dashboard Features

### Citizen Dashboard
- View ration card details
- Check remaining balance
- View transaction history
- Receive SMS/app alerts
- Locate nearby ration shops

### Shopkeeper Dashboard
- View shop stock levels
- Distribute ration to citizens
- Verify citizen identity (Aadhaar/OTP)
- Daily sales report
- Stock management

### Admin Dashboard
- System statistics (users, shops, transactions)
- Fraud detection alerts
- Add/manage ration shops
- Monitor stock distribution
- Generate reports

---

## 🤖 AI Features

### 1. Fraud Detection
Detects suspicious patterns using:
- **Decision Trees** - Rule-based classification
- **Random Forest** - Ensemble predictions
- **Anomaly Detection** - Statistical analysis

**Risk Factors Analyzed:**
- Multiple transactions in 24 hours
- Unusually high quantities
- Transactions outside business hours
- Duplicate/repeat transactions
- Balance anomalies

**Risk Scoring:**
- Score 0-35: ✅ Approve
- Score 35-65: ⚠️ Review
- Score 65-100: 🚫 Block/Flag

### 2. Demand Prediction
Forecasts ration requirements using:
- Historical transaction data
- Seasonal trends
- Family size patterns
- Growth trends

**Helps with:**
- Stock optimization
- Prevent stockouts
- Reduce wastage
- Efficient planning

### 3. Pattern Detection
Identifies suspicious behaviors:
- Excessive transactions
- Unusual patterns
- Duplicate card usage
- Coordinated fraud rings

---

## 🔌 API Endpoints

### Authentication
```
POST   /api/auth/send-otp              - Send OTP via SMS
POST   /api/auth/verify-otp            - Verify OTP and login
```

### Citizen
```
GET    /api/citizen/:userId/dashboard  - Get dashboard data
GET    /api/citizen/:userId/balance    - Get ration balance
GET    /api/citizen/:userId/transactions - Transaction history
GET    /api/citizen/:userId/alerts     - Get alerts
```

### Shopkeeper
```
GET    /api/shopkeeper/:userId/dashboard - Dashboard
POST   /api/shopkeeper/distribute      - Distribute ration
GET    /api/shopkeeper/:shopId/stock   - Shop stock levels
```

### Admin
```
GET    /api/admin/dashboard            - Admin dashboard
POST   /api/admin/add-shop              - Add new shop
GET    /api/admin/shops                - List all shops
GET    /api/admin/fraud-alerts         - Fraud alerts
```

---

## 💾 Database Schema

### Users
```
- aadhaar (unique)
- name
- phone
- email
- user_type (citizen/shopkeeper/admin)
- card_type (APL/BPL/Antyodaya)
- family_members
- shop_id (foreign key for shopkeepers)
```

### Transactions
```
- citizen_id (foreign key)
- shop_id (foreign key)
- item (rice/wheat/sugar/oil)
- quantity
- date
- status
- flagged_by_ai (boolean)
- fraud_risk_score
```

### RationBalance
```
- citizen_id (unique)
- rice, wheat, sugar, oil (current balance)
- allocated_rice, allocated_wheat, etc. (monthly allocation)
```

---

## 📱 Usage Examples

### 1. Citizen Login & Check Balance
```javascript
// From React frontend
const response = await apiService.authService.verifyOTP(
  '444444444444',  // Aadhaar
  '123456',        // OTP
  'citizen'
);
// Navigate to CitizenDashboard
```

### 2. Shopkeeper Distribute Ration
```javascript
await apiService.shopkeeperService.distributeRation({
  citizenId: '444444444444',
  shopId: '507f1f77bcf86cd799439011',
  item: 'rice',
  quantity: 5
});
```

### 3. Check Fraud Risk
```python
from fraud_detection import FraudDetectionML

detector = FraudDetectionML()
result = detector.predict_fraud({
    'citizen_id': '444444444444',
    'quantity': 20,
    'item': 'rice',
    'freq_24h': 3,
    'avg_quantity': 5,
    'ration_balance': 5,
    'allocated': 10
})

# Output: {
#   'is_fraudulent': True,
#   'risk_score': 75,
#   'risk_level': 'high',
#   'action': 'review'
# }
```

### 4. Predict Demand
```python
from fraud_detection import DemandPredictionML

predictor = DemandPredictionML()
predictions = predictor.predict_demand(
    historical_data_df,  # pandas DataFrame
    days_ahead=30
)

# Output: {
#   'rice': {
#     'predicted_daily_average': 150.5,
#     'predicted_monthly_total': 4515,
#     'trend': 'increasing',
#     'recommended_stock': 5418
#   }
# }
```

---

## ⚙️ Configuration

### Environment Variables (.env)
```
MONGODB_URI=mongodb://localhost:27017/ration-shop
PORT=5000
JWT_SECRET=your_secret_key_here
NODE_ENV=development
```

### System Settings (Database)
```
min_fraud_score: 50
max_fraud_score: 80
transaction_limit_24h: 5
enable_ai_detection: true
```

---

## 🧪 Testing

### Test the Frontend
1. Open http://localhost:3000
2. Select "Citizen" user type
3. Enter Aadhaar: `444444444444`
4. Click "Send OTP" (OTP shown in backend console in dev mode)
5. Enter OTP and login

### Test the Backend
```bash
# Test auth endpoint
curl -X POST http://localhost:5000/api/auth/verify-otp \
  -H "Content-Type: application/json" \
  -d '{
    "aadhaar": "444444444444",
    "otp": "123456",
    "userType": "citizen"
  }'
```

### Test AI Module
```bash
cd ai-module
python api.py
```

---

## 🔒 Security Features

✅ JWT Authentication  
✅ Password Hashing (bcrypt)  
✅ Role-Based Access Control  
✅ OTP Verification  
✅ SQL Injection Prevention  
✅ CORS Security  
✅ Rate Limiting (recommended)  

---

## 📈 Performance Optimization

- **Database Indexing** - Indexed key columns for fast queries
- **Pagination** - Fetch large datasets in pages
- **Caching** - Redis for session management
- **API Rate Limiting** - Prevent abuse
- **Load Balancing** - Scale horizontally

---

## 🐛 Troubleshooting

### Frontend won't connect to backend
```
Check if backend is running on port 5000
Verify CORS is enabled in server.js
Check network tab in browser DevTools
```

### MongoDB connection fails
```
Ensure MongoDB is running: mongod
Check connection string in .env
Correct database format: mongodb://localhost:27017/ration-shop
```

### Python AI module errors
```
pip install -r requirements.txt
Verify Python version is 3.7+
Check scikit-learn version compatibility
```

---

## 📚 Additional Resources

- [MongoDB Documentation](https://docs.mongodb.com/)
- [Express.js Guide](https://expressjs.com/)
- [React Documentation](https://react.dev/)
- [Scikit-learn ML Guide](https://scikit-learn.org/)
- [JWT Authentication](https://jwt.io/)

---

## 👥 Contributors & Support

For issues, questions, or suggestions, please create an issue in the repository.

---

## 📄 License

This project is designed for educational purposes. Modify and use as needed.

---

## 🎯 Future Enhancements

- 📱 Mobile app integration (React Native)
- 🔊 Voice assistance (regional languages)
- ⛓️ Blockchain for security
- 🏪 IoT smart weighing machines
- 📊 Advanced analytics dashboard
- 🌐 Multi-language support
- 📍 GPS-based shop location
- 🤖 Facial recognition for verification

---

**Last Updated:** February 23, 2026  
**Version:** 1.0.0

#   r a t i o n - s h o p  
 #   r a t i o n - s h o p  
 #   r a t i o n  
 