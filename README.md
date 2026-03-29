# 🚑 MediRoute AI
### Intelligent Emergency Medical Routing & Triage System

> Built by Jayant Nandan | Full-stack AI-powered emergency response platform

An end-to-end emergency medical routing system with 3 dedicated interfaces — Patient SOS, Hospital Admin Dashboard, and Ambulance Driver App — all connected via real-time WebSockets and powered by an AI triage engine using the Anthropic Claude API.

---

## 🏗️ Architecture

```
mediroute-ai/
├── backend/                  ← Node.js + Express + Socket.io + MongoDB
│   ├── index.js              ← Main server + Socket.io setup
│   ├── models/index.js       ← Mongoose models (User, Hospital, Emergency, Ambulance)
│   ├── routes/
│   │   ├── auth.js           ← JWT auth (register/login)
│   │   ├── emergency.js      ← SOS trigger + smart hospital routing algorithm
│   │   ├── hospital.js       ← Bed management, stats, nearby hospitals
│   │   ├── ambulance.js      ← GPS tracking, dispatch, status
│   │   └── triage.js         ← AI triage brief generation (Claude API)
│   └── middleware/auth.js    ← JWT verification middleware
│
├── frontend-patient/         ← React PWA (Patient SOS App)
│   └── src/App.jsx           ← SOS trigger, symptom selection, live tracking
│
├── frontend-hospital/        ← React (Hospital Admin Dashboard)
│   └── src/App.jsx           ← Bed mgmt, emergency table, AI triage panel
│
└── frontend-ambulance/       ← React (Ambulance Driver App)
    └── src/App.jsx           ← Mission view, navigation, patient info, checklist
```

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🧠 Smart Hospital Routing | Scores hospitals by bed availability, ER wait, specialty match — not just distance |
| 🤖 AI Triage Brief | Claude API generates pre-arrival ER summary from patient symptoms |
| 📡 Real-time Tracking | Socket.io connects patient, ambulance, and hospital live |
| 🗺️ GPS Integration | Ambulance location tracking with Google Maps routing |
| 🏥 Hospital Dashboard | Live bed management, ER load monitoring, emergency table |
| 🚑 Ambulance Driver App | Mission briefing, patient info, pre-dispatch checklist |
| 🔐 JWT Auth | Separate roles for patient, hospital_admin, ambulance_driver |
| 📊 Analytics | Daily stats — cases resolved, critical count, occupancy rate |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Node.js, Express.js |
| Real-time | Socket.io |
| Database | MongoDB + Mongoose |
| Cache | Redis (for bed availability) |
| AI/ML | Anthropic Claude API |
| Frontend | React 18 + Vite |
| Auth | JWT + bcryptjs |
| Maps | Google Maps API |
| SMS/OTP | Twilio |

---

## ⚙️ Setup & Installation

### 1. Clone the Repo
```bash
git clone https://github.com/yourusername/mediroute-ai.git
cd mediroute-ai
```

### 2. Setup Backend
```bash
cd backend
npm install
cp .env.example .env
# Fill in your API keys in .env
npm run dev
```

**.env keys needed:**
| Key | Where to get |
|-----|-------------|
| `ANTHROPIC_API_KEY` | console.anthropic.com |
| `MONGODB_URI` | MongoDB Atlas (free) |
| `GOOGLE_MAPS_API_KEY` | console.cloud.google.com |
| `JWT_SECRET` | Any random string |

### 3. Setup Patient App (Port 5173)
```bash
cd frontend-patient
npm install
cp .env.example .env
npm run dev
```

### 4. Setup Hospital Dashboard (Port 5174)
```bash
cd frontend-hospital
npm install
cp .env.example .env
# Add VITE_HOSPITAL_ID from your MongoDB hospital record
npm run dev -- --port 5174
```

### 5. Setup Ambulance App (Port 5175)
```bash
cd frontend-ambulance
npm install
cp .env.example .env
npm run dev -- --port 5175
```

---

## 🔌 API Reference

### Emergency
| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/emergency/sos` | Trigger SOS, get smart hospital match |
| GET | `/api/emergency/:id` | Get emergency status |
| PATCH | `/api/emergency/:id/status` | Update status |

### Hospital
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/hospital/nearby?lat=&lng=` | Get nearby hospitals |
| GET | `/api/hospital/:id/stats` | Dashboard stats |
| PATCH | `/api/hospital/:id/status` | Update beds/wait time |

### Triage
| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/triage/analyze` | AI triage brief from symptoms |

### Ambulance
| Method | Route | Description |
|--------|-------|-------------|
| PATCH | `/api/ambulance/:id/location` | Update GPS location |
| PATCH | `/api/ambulance/:id/status` | Update dispatch status |

---

## 🌐 Deployment

### Backend → Render
1. Push to GitHub
2. New Web Service on [render.com](https://render.com)
3. Root dir: `backend` | Start: `npm start`
4. Add all `.env` variables

### Patient App → Vercel
```bash
cd frontend-patient && vercel
```

### Hospital Dashboard → Vercel
```bash
cd frontend-hospital && vercel
```

### Ambulance App → Vercel
```bash
cd frontend-ambulance && vercel
```

---

## 📌 Resume Bullet Points

> **MediRoute AI** | React.js, Node.js, MongoDB, Socket.io, Anthropic Claude API, Google Maps API

- Built a 3-sided real-time emergency medical platform (patient, hospital, ambulance) with Socket.io for live coordination across all roles
- Implemented a smart hospital scoring algorithm considering bed availability, ER wait time, and specialty match — optimizing routing beyond simple proximity
- Integrated Anthropic Claude API to auto-generate structured pre-arrival triage briefs from patient symptoms, reducing ER preparation time
- Designed JWT-based multi-role authentication system supporting patient, hospital_admin, and ambulance_driver roles
- Built live ambulance GPS tracking with geospatial MongoDB queries (`$near`, `2dsphere` index) for nearest-unit dispatch

---

## 💡 Scale Into a Startup

- **Pilot**: Approach one hospital in Pune as a PICT student — offer free 3-month pilot
- **Revenue**: SaaS subscription for hospital dashboard (₹5,000–₹20,000/month per hospital)
- **Grants**: Eligible for Smart India Hackathon, Atal Innovation Mission, Google.org Impact Challenge India
- **Research**: Publish routing algorithm comparison (nearest vs. smart scoring) as IEEE paper

---

## 📄 License
MIT
