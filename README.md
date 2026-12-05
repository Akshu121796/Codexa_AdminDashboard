# 🛡️ SafeGuard — Admin Dashboard

**A Real-Time Supervisor Dashboard for the Smart Safety and Assistance System for Sanitation Workers**

🏆 **Built for SAMVED 2026 — PS-4: Smart Safety and Assistance System for Sanitation Workers of Solapur Municipal Corporation (SMC)**

## 📖 Overview

Sanitation workers in manholes and sewers face toxic gases, low oxygen and rising water, with no real-time monitoring or digital record of what happens underground.

SafeGuard Admin Dashboard is the central monitoring interface for supervisors managing these field workers. It shows live environmental sensor data, worker health and location, job dispatch, alerts and permanent safety logs, all updated in real time.

It is one part of the Team Codexa system, which also includes an ESP32-based Sentinel sensor device, a Supervisor (Gatekeeper) app and a Worker mobile app.

## ✨ Features

| Category | Capability |
|---|---|
| 🔐 Authentication | Secure supervisor login and signup with JWT and bcrypt |
| 📊 Dashboard Overview | Live summary of active workers, site safety status and active alerts |
| 🗺️ Live Worker Map | Real-time worker locations on OpenStreetMap with status indicators |
| 🧪 Environmental Monitoring | Live gauges for H₂S, CH₄, O₂ and water level at each site |
| 👷 Worker Management | Add, edit and remove workers; view live vitals |
| 📋 Job Dispatch | Assign jobs from a worker-availability dropdown; start and end jobs |
| 🚨 Alert Center | Real-time alerts with acknowledge and resolve actions |
| 📝 Safety Logs | Permanent log of all safety events with CSV export |
| 📈 Analytics | Gas-level trends, worker health trends and a weekly incident summary |
| ⚙️ Settings | Configurable alert thresholds and notification preferences |

## 🏗️ System Architecture

```
   Sentinel Device (ESP32 + MQ-4, MQ-135, ultrasonic sensors)
                          │
                          ▼
              Cloud Platform (Node.js + Express)
              MongoDB Atlas  •  Socket.io
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
   Admin Dashboard   Supervisor App   Worker App
   (this repo)       (Gatekeeper)     (Mobile)
```

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React · Vite |
| Styling | Tailwind CSS |
| Charts | Recharts |
| Map | Leaflet.js |
| Real-time | Socket.io (client and server) |
| Backend | Node.js · Express |
| Database | MongoDB Atlas |
| Authentication | JWT · bcrypt |

## 📂 Project Structure

```
Codexa_AdminDashboard/
│
├── safeguard-dashboard/        # Frontend
│   ├── src/
│   │   ├── SafetyDashboard.jsx # Main dashboard component
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   └── package.json
│
└── backend/                    # API, database and Socket.io server
    └── .env                    # Create this file (see Installation)
```

## ⚙️ Installation

Requires **Node.js 18+** and a free **MongoDB Atlas** account.

### 1. Clone the Repository

```bash
git clone https://github.com/Akshu121796/Codexa_AdminDashboard.git
cd Codexa_AdminDashboard
```

### 2. Run the Frontend

```bash
cd safeguard-dashboard
npm install
npm run dev
```

Open `http://localhost:5173`.

### 3. Set Up the Backend

From the repository root:

```bash
cd backend
npm install
```

Create a `.env` file in the `backend` folder:

```env
PORT=5000
MONGO_URI=your_mongodb_atlas_uri
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d
IOT_API_KEY=your_iot_device_key
CLIENT_URL=http://localhost:5173
```

### 4. Seed and Run the Backend

```bash
npm run seed
npm run dev
```

The server runs at `http://localhost:5000`.

### 5. Log In

After seeding, use the demo supervisor account:

| Field | Value |
|---|---|
| Email | `supervisor@safeguard.in` |
| Password | `password123` |

> These are demo credentials for local testing only. Change them and use your own secrets before deploying.

## 🧭 Application Modules

- Dashboard Overview
- Live Worker Map
- Environmental Monitoring
- Worker Management
- Job Dispatch
- Alert Center
- Safety Logs
- Analytics
- Settings

## 🔄 Demo Workflow

1. Log in as a supervisor
2. Check site safety status and live gas and water-level readings
3. Add a worker, or pick an available one
4. Dispatch a job and start it
5. Watch worker location and vitals on the live map
6. Acknowledge and resolve alerts as they appear
7. Review the safety log and export it as CSV
8. Open Analytics for gas and health trends

## 🔗 Related Repositories

| Component | Repository |
|---|---|
| Supervisor (Gatekeeper) App | [samved_supervisor_app](https://github.com/kaveesh-kadirvel/samved_supervisor_app) |
| Worker App | [codexa_worker_app](https://github.com/kaveesh-kadirvel/codexa_worker_app) |

## 👥 Team

**Team Codexa** — SIES Graduate School of Technology, Navi Mumbai

| Name | Branch |
|---|---|
| Akshata Chettiar | Computer Engineering |
| Boga Pavitra Raghunath | Computer Engineering |
| Arohi Pathak | Computer Engineering |
| Kaveesh Kadirvel | Information Technology |
| Devanshu Bansode | IoT |

**Mentor:** Dr. Aparna Bhonde

---

🛡️ **SafeGuard — Keeping Sanitation Workers Safe, in Real Time.**
