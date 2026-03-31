# 🚀 Commodo
![Flutter](https://img.shields.io/badge/Flutter-Mobile-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-API-000000?logo=express&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-RealTime-010101?logo=socket.io&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-Cloud-0078D4?logo=microsoftazure&logoColor=white)
![Cosmos DB](https://img.shields.io/badge/CosmosDB-NoSQL-0078D4)
![AI](https://img.shields.io/badge/AI-Context--Aware-FF4B4B)

> **“Stop planning. Start doing.”**

Commodo is a **context-aware AI task manager** that transforms how people interact with their tasks.  
Instead of manually organizing to-do lists, users simply **capture tasks**, and Commodo automatically:

- prioritizes them based on habits and context  
- schedules them at the right time  
- notifies users when action is most optimal  

Built in **48 hours by a 4-member team**, Commodo is evolving into a **personal AI coach** that adapts to user behavior over time.

---

## 🏆 Achievements

- 🥇 **1st Place – AppDev Category**, Polihack v18 (Dec 2025)  
- 🚀 **Selected for Innovation Labs 2026**  
- 👥 Built by a team with proven collaboration and hackathon success  

---

## ⚙️ Core Capabilities

- 🧭 **Context-aware prioritization**  
  Uses location, time, and behavioral patterns

- 🎤 **Voice-first task capture**  
  “Brain dump” tasks instantly without friction

- 🤖 **AI-assisted scheduling**  
  Automatically assigns optimal execution time

- 💬 **Chat-based interaction**  
  Natural language interface with memory

- 🔔 **Smart notifications engine**  
  Converts events into actionable tasks

- 📍 **Real-world context integration**  
  Uses environmental and behavioral signals

---

## 🎯 Target Market

Commodo is built for:

- 👨‍💻 **Young professionals** with overloaded schedules  
- 🚀 **High achievers** optimizing productivity  
- 🏢 **Companies** improving team efficiency  

---

## 💰 Business Model

Freemium model:

- 🆓 **Free Tier**  
  AI-powered task manager

- 💎 **Premium ($7/month)**  
  Personal AI Coach that:
  - learns habits  
  - improves consistency  
  - provides proactive guidance  

---

## 🏗️ Tech Stack

- **Mobile:** Flutter (Dart)  
- **Backend:** Node.js + Express + Socket.IO  
- **AI Layer:** MCP Server (TypeScript)  
- **Cloud:** Azure  
  - Azure SQL  
  - Cosmos DB  
  - Azure AI Foundry  
  - Azure Maps  

---

## 🧩 Architecture

mobile_flutter/      → user interaction (tasks, voice, chat)  
local-sql-bridge/    → backend orchestration + APIs  
mcp-server/          → AI tools + context processing  

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- Flutter 3.27+
- Android Studio
- Azure credentials

### Setup

```
copy .env.example .env
```

```
cd mcp-server && npm install
cd ../local-sql-bridge && npm install
cd ../mobile_flutter && flutter pub get
```

### Run Backend

```
# Windows
start_backend.bat

# Linux/macOS
./start_backend.sh
```

### Run App

```
cd mobile_flutter
flutter run
```

---

## 🔌 API Endpoints

- `GET /api/health`
- `POST /api/notifications`
- `POST /api/process-notifications`
- `GET /api/tasks`
- `POST /api/chat/message`
- `POST /api/voice-command`
- `POST /api/sync-location`

---

## 🔮 Future Direction

Commodo is evolving into a **full AI behavioral system**:

- learns user habits automatically  
- predicts optimal action timing  
- provides proactive recommendations  
- becomes a **digital productivity coach**

---

## 🤝 Ask

We are looking for:

- feedback  
- mentorship  
- early adopters  
- strategic guidance  
