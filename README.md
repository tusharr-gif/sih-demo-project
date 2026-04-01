# 🛡️ India DMS - Next-Gen Real-time Disaster Management System

India DMS is a **defense-grade, real-time command center** designed for national disaster monitoring, resource coordination, and predictive analysis.

---

## ⚡ CORE CAPABILITIES

- **🔴 Real-time Control Engine**: Instant state updates across all clients using Socket.io (no refresh required).
- **🌍 Dynamic Situation Map**: Live tracking of incidents, disaster zones, and moving resource clusters.
- **🧠 AI Predictive Intelligence**: Proactive risk assessment and smart deployment suggestions powered by simulated ML models.
- **🚨 Multi-Tier Alert System**: Instant broadcasting of Critical, Severe, Moderate, and Advisory alerts with visual & auditory cues.
- **🛸 Antigravity UI/UX**: Premium dark theme with glassmorphism, smooth Framer Motion animations, and high-frequency live data pulses.

---

## 🏗️ SYSTEM ARCHITECTURE

```mermaid
graph TD
    subgraph Frontend [Next.js App]
        UI[React Components]
        Context[Socket Context]
        PWA[Service Worker / manifest.json]
    end

    subgraph Backend [Node.js / Express]
        API[REST Endpoints]
        Socket[Socket.io Server]
        Auth[JWT Middleware]
        Sim[Live Simulator]
    end

    subgraph Persistence [Database]
        DB[(MongoDB / PostGIS)]
    end

    UI <--> Context
    Context <--> Socket
    UI <--> API
    API <--> DB
    Socket <--> Sim
```

---

## 🚀 GETTING STARTED

### 1. Prerequisites
- Node.js (v18+)
- MongoDB (Running locally or an Atlas URI)

### 2. Backend Setup
```bash
cd backend
npm install
# Update .env with your MONGO_URI and JWT_SECRET
npm run seed # (Optional) Seed the database with initial stats
npm run dev
```

### 3. Frontend Setup
```bash
cd frontend
npm install
# Update .env.local with your backend URL
npm run dev
```

---

## 🛠️ TECH STACK (STRICT)

| Component | Technology |
|---|---|
| **Frontend** | Next.js 15, Tailwind CSS, Framer Motion |
| **Backend** | Node.js, Express, Socket.io |
| **Database** | MongoDB + Mongoose |
| **Maps** | Leaflet.js |
| **Icons** | Lucide React |

---

## 📡 REAL-TIME CHANNELS (SOCKET.IO)

The system listens for and emits the following high-priority events:
- `new_alert`: Broadcasts critical warnings to all active users.
- `incident_updated`: Synchronizes the status of ongoing rescue operations.
- `resource_pulse`: Pushes fractional resource movements for live "breathing" UI effect.
- `new_incident`: Real-time marker placement on the situation map.

---

## ⚙️ ANTIGRAVITY CONFIGURATION

- **Offline Sync**: PWA support via `manifest.json`.
- **Mock Data Pulse**: The server includes an internal simulator (`socket/index.js`) that generates mock activity every 10 seconds to showcase live behavior.
- **Predictive Suggestion Engine**: Located in `components/AIAnalyticCard.tsx`, processing live alerts into actionable "Executive Protocols".

---

## 🔐 SECURITY & ROLES

- **ADMIN**: Access to full command center, alert broadcasting, and resource reallocation.
- **RESPONDER**: Update incident status, report on-ground changes, and view assigned zones.
- **PUBLIC**: Read-only access to alerts, public map view, and incident reporting.

---

> [!IMPORTANT]
> **Production Deployment Tip**: For high-scale deployments, use **Redis Pub/Sub** to scale Socket.io across multiple backend instances.
