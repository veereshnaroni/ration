# 📊 Project Structure & Architecture Overview

## 🏗️ Complete Project Layout

```
ration shop/
│
├─ 📄 README.md ......................... Main project documentation
├─ 📄 QUICK_START.md ................... 5-minute setup guide  
├─ 📄 PROJECT_SUMMARY.md .............. What was created
│
├─ 📁 e-ration-app/ ................... REACT FRONTEND (Port 3000)
│  ├─ SETUP_GUIDE.md
│  ├─ package.json ..................... React dependencies
│  ├─ public/
│  │  ├─ index.html
│  │  ├─ manifest.json
│  │  └─ robots.txt
│  └─ src/
│     ├─ App.js ....................... Main component & routing
│     ├─ App.css ...................... Global styles
│     ├─ index.js ..................... React entry point
│     ├─ index.css
│     │
│     ├─ components/ .................. React Components (4 files)
│     │  ├─ Login.js .................. Aadhaar + OTP login
│     │  ├─ CitizenDashboard.js ....... Balance, transactions, alerts
│     │  ├─ ShopkeeperDashboard.js .... Stock, distributions
│     │  └─ AdminDashboard.js ......... Stats, fraud alerts, shops
│     │
│     ├─ services/ .................... API Communication
│     │  └─ api.js .................... Axios client + all endpoints
│     │
│     ├─ styles/ ...................... CSS Styling
│     │  ├─ Login.css ................. Login page styles
│     │  └─ Dashboard.css ............. Dashboard styles
│     │
│     ├─ utils/ ....................... Helper Functions
│     │  └─ helpers.js ................ Validation, formatting, storage
│     │
│     └─ pages/
│        └─ login.js .................. (existing)
│
├─ 📁 backend/ ......................... NODE.JS BACKEND (Port 5000)
│  ├─ SETUP_GUIDE.md
│  ├─ server.js ....................... Express server setup
│  ├─ package.json ..................... Dependencies
│  ├─ .env ............................ Environment variables
│  │
│  ├─ models/ ......................... MongoDB Schemas (4 files)
│  │  ├─ User.js ...................... Citizen, Shopkeeper, Admin
│  │  ├─ Transaction.js ............... Transaction tracking
│  │  ├─ Shop.js ...................... Shop inventory
│  │  └─ RationBalance.js ............. Per-citizen balance
│  │
│  ├─ routes/ ......................... API Endpoints (4 files)
│  │  ├─ auth.routes.js ............... /api/auth (OTP)
│  │  ├─ citizen.routes.js ............ /api/citizen (Dashboard)
│  │  ├─ shopkeeper.routes.js ......... /api/shopkeeper (Distribute)
│  │  └─ admin.routes.js .............. /api/admin (Management)
│  │
│  ├─ middleware/ ..................... Express Middleware
│  │  └─ auth.js ...................... JWT verification, RBAC
│  │
│  └─ config/ ......................... Configuration
│     └─ fraudDetection.js ............ Fraud detection logic
│
├─ 📁 ai-module/ ....................... PYTHON AI/ML (Optional)
│  ├─ SETUP_GUIDE.md
│  ├─ fraud_detection.py .............. ML Models
│  │  └─ FraudDetectionML ............ Decision Tree + Random Forest
│  │  └─ DemandPredictionML .......... Forecasting algorithms
│  ├─ api.py .......................... API Wrapper
│  │  └─ FraudDetectionAPI .......... Connect to backend
│  └─ requirements.txt ................ Python dependencies
│
└─ 📁 database/ ........................ DATABASE SETUP
   ├─ schema.sql ...................... Table definitions (8 tables)
   └─ sample_data.sql ................. Test data & setup
```

---

## 🔄 System Architecture

```
┌──────────────────────────────────────────────────────────┐
│                     USER BROWSER                          │
│                  (http://localhost:3000)                  │
└──────────────────────────────────────────────────────────┘
                            ↓
                      (HTTP/REST API)
                            ↓
┌──────────────────────────────────────────────────────────┐
│              REACT FRONTEND (Port 3000)                   │
│                                                           │
│  ┌─────────────────────────────────────────────────┐    │
│  │  Login Component (Aadhaar + OTP)                │    │
│  └─────────────────────────────────────────────────┘    │
│                            ↓                              │
│  ┌──────────────────────────────────────────────┐       │
│  │  ┌──────────────┐  ┌───────────────────┐    │       │
│  │  │  Citizen     │  │  Shopkeeper       │    │       │
│  │  │  Dashboard   │  │  Dashboard        │    │       │
│  │  └──────────────┘  └───────────────────┘    │       │
│  │         ↓                   ↓                 │       │
│  │  ┌──────────────┐  ┌───────────────────┐    │       │
│  │  │  Balance     │  │  Stock Mgmt       │    │       │
│  │  │  Transactions│  │  Distributions    │    │       │
│  │  └──────────────┘  └───────────────────┘    │       │
│  │         ↓                   ↓                 │       │
│  │  ┌──────────────────────────────────────┐   │       │
│  │  │  Admin Dashboard                     │   │       │
│  │  │  - Statistics                        │   │       │
│  │  │  - Fraud Alerts (AI)                 │   │       │
│  │  │  - Shop Management                   │   │       │
│  │  └──────────────────────────────────────┘   │       │
│  └──────────────────────────────────────────────┘       │
│                                                          │
│  Services Layer (api.js)                                │
│  - authService                                          │
│  - citizenService                                       │
│  - shopkeeperService                                    │
│  - adminService                                         │
└──────────────────────────────────────────────────────────┘
                            ↓
                      (HTTP/REST API)
                            ↓
┌──────────────────────────────────────────────────────────┐
│            NODE.JS BACKEND (Port 5000)                   │
│                                                          │
│  ┌─────────────────────────────────────────────┐        │
│  │  Express Server (server.js)                 │        │
│  │  - CORS enabled                             │        │
│  │  - JSON parsing                             │        │
│  │  - Error handling                           │        │
│  └─────────────────────────────────────────────┘        │
│                       ↓                                   │
│  ┌────────────────────────────────────────┐             │
│  │  Routes Layer                           │             │
│  ├────────────────────────────────────────┤             │
│  │  /api/auth          → auth.routes.js   │             │
│  │  /api/citizen       → citizen.routes.js│             │
│  │  /api/shopkeeper    → shop.routes.js   │             │
│  │  /api/admin         → admin.routes.js  │             │
│  └────────────────────────────────────────┘             │
│                       ↓                                   │
│  ┌────────────────────────────────────────┐             │
│  │  Middleware (auth.js)                   │             │
│  │  - JWT verification                     │             │
│  │  - Role-based access control            │             │
│  └────────────────────────────────────────┘             │
│                       ↓                                   │
│  ┌────────────────────────────────────────┐             │
│  │  Controllers/Business Logic             │             │
│  │  - User authentication                  │             │
│  │  - Ration distribution                  │             │
│  │  - Transaction tracking                 │             │
│  │  - Fraud detection calls                │             │
│  └────────────────────────────────────────┘             │
│                       ↓                                   │
│  ┌────────────────────────────────────────┐             │
│  │  Models (MongoDB Schemas)                │             │
│  │  ┌──────────────────────────────────┐   │             │
│  │  │  User, Transaction, Shop,        │   │             │
│  │  │  RationBalance, FraudAlert       │   │             │
│  │  └──────────────────────────────────┘   │             │
│  └────────────────────────────────────────┘             │
│                       ↓                                   │
│  ┌────────────────────────────────────────┐             │
│  │  Fraud Detection Module (config)        │             │
│  │  - ML scoring                           │             │
│  │  - Rule-based detection                 │             │
│  └────────────────────────────────────────┘             │
└──────────────────────────────────────────────────────────┘
         ↓                                  ↓
      (Query)                          (ML Requests)
         ↓                                  ↓
┌─────────────────────────┐    ┌──────────────────────────┐
│   MONGODB DATABASE       │    │  PYTHON AI/ML (Port 5001)│
│   (Port 27017)           │    │                          │
│                          │    │  FraudDetectionML        │
│  - users                 │    │  - Decision Tree         │
│  - transactions          │    │  - Random Forest         │
│  - shops                 │    │  - Risk Scoring (0-100)  │
│  - ration_balance        │    │                          │
│  - fraud_alerts          │    │  DemandPredictionML      │
│  - admin_logs            │    │  - Forecasting           │
│                          │    │  - Trend Analysis        │
└─────────────────────────┘    │  - Stock Optimization    │
                                │                          │
                                │  FraudDetectionAPI       │
                                │  - Backend Integration   │
                                │  - Async Processing      │
                                └──────────────────────────┘
```

---

## 👥 User Roles & Access

```
┌─────────────────────────────────────────────────────────┐
│           AUTHENTICATION (OTP-Based)                     │
│                                                          │
│  Aadhaar + Mobile Number → OTP → JWT Token             │
└─────────────────────────────────────────────────────────┘
           ↓              ↓              ↓
           │              │              │
    ┌──────▼──────┐ ┌─────▼─────┐ ┌────▼──────┐
    │   CITIZEN   │ │ SHOPKEEPER│ │   ADMIN   │
    └──────┬──────┘ └─────┬─────┘ └────┬──────┘
           │              │            │
    ┌──────▼────────────┐ │ ┌──────────▼─────────────┐
    │ Dashboard Read   │ │ │ RBAC Middleware       │
    │ - View Balance   │ │ │ - Verifies JWT        │
    │ - View History   │ │ │ - Checks User Type    │
    │ - View Alerts    │ │ │ - Routes Requests     │
    │                  │ │ │                       │
    ├──────────────────┤ │ │ ┌──────────────────┐  │
    │ Limited Write    │ │ │ │ CITIZEN Access   │  │
    │ - No creation    │ │ │ │ - GET only       │  │
    │ - No deletion    │ │ │ └──────────────────┘  │
    └──────────────────┘ │ │                       │
                         │ │ ┌──────────────────┐  │
                    ┌────▼─▼─▼─┐ SHOPKEEPER      │  │
                    │ Dashboard │ - GET/POST    │  │
                    │ - View    │ - Distribute  │  │
                    │ - Create  │ - View Stock  │  │
                    │ - Update  │ - Reports     │  │
                    └────┬──────┘ └──────────────┘  │
                         │                         │
                    ┌────▼──────────────────────┐  │
                    │ ADMIN Dashboard           │  │
                    │ - Full CRUD              │  │
                    │ - User Management        │  │
                    │ - Fraud Override         │  │
                    │ - System Configuration   │  │
                    └──────────────────────────┘  │
                                                  │
                         └──┬──────────────────────┘
                            │
                    ┌───────▼────────┐
                    │  Database      │
                    │  Access        │
                    └────────────────┘
```

---

## 🔐 Authentication Flow

```
User Login Request (Aadhaar: 444444444444)
         ↓
┌─────────────────────────────────────┐
│ /api/auth/send-otp                  │
│ Generate 6-digit OTP                │
│ Send via SMS (or show in dev mode)  │
└────────────┬────────────────────────┘
             ↓
User Receives OTP
             ↓
User Submits OTP
             ↓
┌────────────────────────────────────────┐
│ /api/auth/verify-otp                   │
│ - Verify OTP matches                   │
│ - Find/Create user in database         │
│ - Generate JWT token                   │
│ - Return user data + token             │
└────────────┬───────────────────────────┘
             ↓
┌────────────────────────────────────────┐
│ Token stored in localStorage           │
│ Attached to all API requests           │
│ (Authorization: Bearer {token})        │
└────────────┬───────────────────────────┘
             ↓
┌────────────────────────────────────────┐
│ Route to appropriate dashboard         │
│ - Citizen → CitizenDashboard          │
│ - Shopkeeper → ShopkeeperDashboard    │
│ - Admin → AdminDashboard              │
└────────────────────────────────────────┘
```

---

## 💾 Database Relationships

```
┌─────────────────────────────────────────────────────────┐
│                   USERS Table                            │
│ PK: id                                                   │
│ - aadhaar (UNIQUE)                                      │
│ - name, phone, email                                    │
│ - user_type (citizen/shopkeeper/admin)                 │
│ - card_type (APL/BPL/Antyodaya)                       │
│ - family_members                                        │
│ - shop_id (FK → SHOPS)                                │
└──────────┬──────────────────────────────────────────────┘
           │
    ┌──────┴──────────────────┐
    │                         │
    ↓ 1:1                     ↓ N:1
                              
┌──────────────────────┐  ┌──────────────────────┐
│ RATION_BALANCE       │  │ SHOPS                │
│ PK: id               │  │ PK: id               │
│ - citizen_id (FK)    │  │ - name, location     │
│ - rice, wheat        │  │ - manager            │
│ - sugar, oil         │  │ - manager_id (FK)    │
│ - allocated_*        │  │ - stock (json)       │
│ - last_updated       │  │ - status             │
└──────────────────────┘  └──────┬───────────────┘
                                 │
                                 ↑ N:1
                                 
┌──────────────────────────────────────────────────────┐
│ TRANSACTIONS                                          │
│ PK: id                                                │
│ - citizen_id (FK → USERS)                            │
│ - shop_id (FK → SHOPS)                               │
│ - item (rice/wheat/sugar/oil)                        │
│ - quantity, unit                                      │
│ - date                                                │
│ - status (pending/completed/failed)                  │
│ - flagged_by_ai (boolean)                            │
│ - fraud_risk_score (0-100)                           │
└──────────────────────────────────────────────────────┘
         │
         ↓ 1:N
         
┌──────────────────────────────────────────────────────┐
│ FRAUD_ALERTS                                          │
│ PK: id                                                │
│ - transaction_id (FK)                                 │
│ - alert_type                                          │
│ - severity (low/medium/high)                         │
│ - description                                         │
│ - action_taken                                        │
│ - resolved_at                                         │
└──────────────────────────────────────────────────────┘
```

---

## 🤖 AI/ML Fraud Detection Pipeline

```
Transaction Request
        ↓
┌───────────────────────────────────────┐
│ Extract Transaction Features           │
├───────────────────────────────────────┤
│ 1. Frequency (24h)                    │
│ 2. Quantity anomaly                   │
│ 3. Time pattern (0-23)                │
│ 4. Item duplication                   │
│ 5. Balance ratio                      │
│ 6. Item type encoding                 │
│ 7. Item variety                       │
│ 8. Family size normalization          │
└────────────┬────────────────────────────┘
             ↓
    ┌────────────────────────┐
    │ Feature Normalization  │
    │ StandardScaler fit     │
    └────────────┬───────────┘
                 ↓
        ┌────────────────────┐
        │ ML Model Ensemble  │
        └────────┬───────────┘
                 ↓
    ┌────────────────────────────────────┐
    │ Decision Tree Classifier           │
    │ predict_proba → [0.0-1.0]         │
    └────────────┬───────────────────────┘
                 ↓
    ┌────────────────────────────────────┐
    │ Random Forest Classifier           │
    │ predict_proba → [0.0-1.0]         │
    └────────────┬───────────────────────┘
                 ↓
        ┌───────────────────────────────┐
        │ Average Both Predictions      │
        │ Risk Score = (DT + RF) / 2    │
        │ Multiply by 100 → 0-100 scale │
        └────────────┬──────────────────┘
                     ↓
    ┌────────────────────────────────────┐
    │ Generate Risk Level & Action       │
    ├────────────────────────────────────┤
    │ Score 0-35   → Approve ✅         │
    │ Score 35-65  → Review ⚠️          │
    │ Score 65-80  → Flag 🚫            │
    │ Score 80-100 → Block 🚫           │
    └────────────┬───────────────────────┘
                 ↓
    ┌────────────────────────────────────┐
    │ Generate Explanation               │
    │ (List reasons for risk)            │
    └────────────┬───────────────────────┘
                 ↓
        ┌──────────────────┐
        │ Return Result    │
        │ {                │
        │  is_fraudulent,  │
        │  risk_score,     │
        │  action,         │
        │  explanation     │
        │ }                │
        └──────────────────┘
```

---

## 📡 API Endpoints Summary

```
AUTHENTICATION
├─ POST   /api/auth/send-otp .............. Send OTP to phone
└─ POST   /api/auth/verify-otp ........... Verify OTP & login

CITIZEN
├─ GET    /api/citizen/:userId/dashboard . Get dashboard
├─ GET    /api/citizen/:userId/balance ... Get ration balance  
├─ GET    /api/citizen/:userId/transactions List transactions
└─ GET    /api/citizen/:userId/alerts .... Get notifications

SHOPKEEPER
├─ GET    /api/shopkeeper/:userId/dashboard Dashboard
├─ POST   /api/shopkeeper/distribute ..... Distribute ration
├─ GET    /api/shopkeeper/:shopId/stock .. Shop inventory
└─ GET    /api/shopkeeper/:shopId/sales-report Daily report

ADMIN
├─ GET    /api/admin/dashboard ........... Admin dashboard
├─ POST   /api/admin/add-shop ............ Create new shop
├─ GET    /api/admin/shops .............. List all shops
├─ GET    /api/admin/fraud-alerts ....... Fraud flagged items
├─ POST   /api/admin/update-stock ....... Update shop stock
└─ POST   /api/admin/generate-report .... Create reports
```

---

## 📦 Component Hierarchy

```
App
├─ [State: isLoggedIn, currentUser, loading]
│
├─ Login
│  └─ [State: aadhaar, otp, userType, loading, error]
│     └─ Calls: authService.sendOTP() / verifyOTP()
│
├─ CitizenDashboard (if user.userType === 'citizen')
│  ├─ [State: balance, transactions, alerts, loading]
│  ├─ useEffect: fetch citizen/dashboard
│  │
│  └─ Displays:
│     ├─ Ration Card Info (Static)
│     ├─ Ration Balance (Dynamic)
│     ├─ Alerts Widget
│     └─ Transaction History Table
│
├─ ShopkeeperDashboard (if user.userType === 'shopkeeper')
│  ├─ [State: stock, distributions, report, loading]
│  ├─ useEffect: fetch shopkeeper/dashboard
│  │
│  └─ Displays:
│     ├─ Current Stock Cards
│     ├─ Distribution Form
│     ├─ Sales Report
│     └─ Distributions Table
│
└─ AdminDashboard (if user.userType === 'admin')
   ├─ [State: stats, alerts, shops, showAddShop]
   ├─ useEffect: fetch admin/dashboard
   │
   └─ Displays:
      ├─ Statistics Grid
      ├─ Add Shop Form
      ├─ Fraud Alerts Section
      ├─ Stock Distribution
      └─ Shops Table
```

---

## 🎯 Data Flow Example: Ration Distribution

```
1. SHOPKEEPER INITIATES
   ShopkeeperDashboard receives form submission
   ↓
2. FRONTEND
   citizenId: "444444444444"
   shopId: "507f1f77bcf86cd799439011"
   item: "rice"
   quantity: 5
   ↓
3. API CALL
   POST /api/shopkeeper/distribute
   Headers: Authorization: Bearer {token}
   Body: {citizenId, shopId, item, quantity}
   ↓
4. BACKEND AUTHENTICATION
   Middleware checks JWT token
   Verifies user is shopkeeper
   ↓
5. BUSINESS LOGIC
   ├─ Get citizen info
   ├─ Get shop info
   ├─ Check stock available
   ├─ Call AI fraud detection
   │  ├─ Extract features from transaction
   │  ├─ Run ML models
   │  └─ Return risk_score
   │
   ├─ Create transaction record
   ├─ Update shop stock
   ├─ Update citizen ration balance
   └─ Log action
   ↓
6. DATABASE UPDATES
   ├─ INSERT transactions
   ├─ UPDATE shops SET stock
   ├─ UPDATE ration_balance
   └─ INSERT fraud_alerts (if flagged)
   ↓
7. RESPONSE
   {
     message: "Distribution completed",
     transaction: {...},
     fraudWarning: "Transaction flagged" (if risky)
   }
   ↓
8. FRONTEND UPDATE
   ├─ Show success message
   ├─ Refresh distributions list
   ├─ Update stock display
   └─ Show warning if flagged
```

---

## 🔍 Request/Response Example

```
REQUEST (Frontend):
┌──────────────────────────────────────────────────┐
POST /api/auth/verify-otp
Content-Type: application/json

{
  "aadhaar": "444444444444",
  "otp": "123456", 
  "userType": "citizen"
}
└──────────────────────────────────────────────────┘

BACKEND PROCESSING:
┌──────────────────────────────────────────────────┐
1. Verify OTP (check OTP storage)
2. Find user in database
3. Generate JWT token
4. Return user object + token
└──────────────────────────────────────────────────┘

RESPONSE (Backend):
┌──────────────────────────────────────────────────┐
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "aadhaar": "444444444444",
    "name": "Ravi Sharma",
    "userType": "citizen",
    "cardType": "BPL",
    "familyMembers": 4,
    "shopId": null
  }
}
└──────────────────────────────────────────────────┘

FRONTEND HANDLING:
┌──────────────────────────────────────────────────┐
1. Store token in localStorage
2. Store user in localStorage
3. Set isLoggedIn = true
4. Redirect to CitizenDashboard
└──────────────────────────────────────────────────┘
```

---

**Complete system ready for development and deployment!** 🚀

See [README.md](README.md) for full details.

