# MonsoonMesh - Interview Cheat Sheet (Quick Reference)

---

## 🎯 **30 Second Intro (START HERE)**

"I built **MonsoonMesh**, a web application that helps emergency teams manage flood incidents in real-time. When someone reports flooding, the app calculates risk automatically and alerts operators so they can respond faster. It's built with **React** (frontend), **Express.js** (backend), **PostgreSQL** (database), and runs on **Docker**."

---

## 📊 **System in 1 Picture**

```
User (React)
    ↓↑ (HTTP + WebSocket)
API (Express.js)
    ↓↑ (SQL Queries)
Database (PostgreSQL)
    ← Background Jobs (BullMQ) → External APIs (Weather)
```

---

## 🔧 **Tech Stack (Why Each)**

| Tech | Why | What It Does |
|------|-----|-------------|
| **React** | Easy UI, reusable components | Builds the website user sees |
| **Express.js** | Fast, lightweight, real-time ready | Handles all logic and data |
| **PostgreSQL** | Strong consistency, geographic queries | Stores all data |
| **PostGIS** | Geographic data support | Location-based queries |
| **Redis** | Very fast cache | Makes app faster |
| **BullMQ** | Reliable background jobs | Schedules tasks (fetch weather, calculate risk) |
| **WebSocket** | Real-time 2-way | Instant updates to all users |
| **Docker** | Reproducible environments | Easy deployment |

---

## ✅ **What Works**

- ✅ User authentication (login/register)
- ✅ Create incidents with location + photos
- ✅ Update incident status (workflow enforcement)
- ✅ See all incidents on map
- ✅ Real-time risk assessment
- ✅ Real-time WebSocket updates
- ✅ 79+ automated tests
- ✅ Audit logging (who did what)
- ✅ Role-based access (ADMIN/OPERATOR/FIELD_REPORTER)
- ✅ Docker deployment

---

## ❌ **What Doesn't Work / Limitations**

- ❌ Not deployed to AWS/GCP/Azure (ready but not deployed)
- ❌ No SMS/Email notifications
- ❌ No mobile app (web only)
- ❌ External APIs need credentials (using mock data)
- ⚠️ Single server (not distributed)

---

## 🎓 **Answer Template (For Any Question)**

**Q: "How do you handle X?"**

A: "
1. **Problem**: [What was the issue?]
2. **Solution**: [What did you use?]
3. **Why**: [Why that choice?]
4. **Result**: [What benefit?]
"

**Example - Authentication:**

"
1. **Problem**: Need secure login
2. **Solution**: JWT tokens + bcrypt hashing
3. **Why**: JWT is stateless (scalable), bcrypt is industry standard
4. **Result**: Users stay logged in securely, even with multiple servers
"

---

## 🔐 **Security Features (Explain Like This)**

| Feature | What | Why |
|---------|------|-----|
| **JWT Tokens** | Encrypted proof of login | User doesn't need to resend password every time |
| **Bcrypt Hashing** | Password is scrambled, not stored | If database hacked, passwords still safe |
| **Role-based Access** | ADMIN/OPERATOR/FIELD_REPORTER | Field reporter can't see other reports |
| **Input Validation** | Check all data before using | Prevents hacker injections |
| **Audit Logging** | Log every action | Know exactly who did what, when |

---

## 📈 **Data Flow (3 Scenarios)**

### **Scenario 1: User Creates Incident**
```
1. User fills form → 2. Frontend validates → 3. Sends to backend
4. Backend checks auth → 5. Validates data → 6. Stores in database
7. Backend sends response → 8. Frontend shows success
9. WebSocket broadcasts → 10. All operators see new incident
```

### **Scenario 2: Operator Changes Status**
```
1. Operator clicks "Approve"
2. Frontend sends update to backend
3. Backend validates state machine (can transition from PENDING → VERIFIED)
4. Backend updates database
5. Backend broadcasts: "Incident 123 is now VERIFIED"
6. All connected clients see update instantly
```

### **Scenario 3: Background Job (Every 5 Minutes)**
```
1. BullMQ timer triggers
2. Worker fetches weather from IMD/NASA-GPM/OpenWeatherMap
3. Stores in database
4. Triggers risk recalculation
5. Users see updated risk on dashboard (real-time)
```

---

## 💻 **Code Walkthrough (What to Show)**

**GitHub**: https://github.com/Muktesh001/MonsoonMesh

**Key Files to Show**:

1. **Backend Logic** → `apps/api/src/routes.ts`
   - Shows all 30+ endpoints organized
   - Clean, readable code
   - Shows business logic

2. **Authentication** → `apps/api/src/middleware/auth.ts`
   - Shows JWT verification
   - Shows role checking

3. **Business Logic** → `apps/api/src/services/risk.ts`
   - Shows risk calculation formula
   - Shows how formula works

4. **Tests** → `apps/api/src/__tests__/incidents.test.ts`
   - Shows test structure
   - Shows coverage

5. **Frontend Component** → `apps/web/src/pages/IncidentsPage.tsx`
   - Shows React component
   - Shows API integration

6. **Deployment** → `docker-compose.yml`
   - Shows all 8 services
   - Shows how they connect

---

## ❓ **Common Questions & 2-Minute Answers**

### **Q: Why PostgreSQL instead of MongoDB?**
A: "We needed strong relationships between data (users → incidents → zones) and geographic queries (which zone contains this incident?). MongoDB is flexible but doesn't do geographic queries well. PostgreSQL with PostGIS extension is perfect for this."

### **Q: Why WebSocket instead of polling?**
A: "If frontend polled every second, 100 users = 360,000 requests per hour. Wasteful. WebSocket is persistent connection. Backend only sends data when something actually changes. Much faster, less bandwidth."

### **Q: Why background jobs (BullMQ) instead of cronjobs?**
A: "BullMQ is reliable - if system crashes, job retries. With cronjobs, if crash happens, job might not run. BullMQ also handles scaling - if you have 10 worker servers, all share same job queue."

### **Q: Why JWT instead of session cookies?**
A: "JWT is stateless. Backend doesn't need to store session data. Scalable - if you have 10 API servers, any server can verify any JWT. With sessions, you'd need shared session storage."

### **Q: Why 79+ tests?**
A: "Tests catch bugs before production. When I make changes, tests run automatically. If I broke something, I know immediately. 79+ tests means critical paths are covered."

### **Q: How would you handle 100,000 concurrent users?**
A: "
1. **Multiple API servers** behind load balancer
2. **Database read replicas** for queries (write to primary)
3. **Redis clusters** instead of single Redis
4. **CDN** for static files
5. **Multiple background workers** processing jobs in parallel
6. **Monitoring** to alert if any service overloaded"

### **Q: What's your biggest learning?**
A: "Understanding tradeoffs. For example, JWT vs sessions - JWT is simpler but less flexible. WebSocket vs polling - WebSocket is better but more complex. Good engineering is picking the right tool for the problem."

---

## 🏃 **If Running Out of Time**

**Focus on these 3 things:**

1. **Architecture**: "Frontend → API → Database, with caching and real-time updates"
2. **Security**: "JWT tokens, role-based access, audit logging"
3. **Quality**: "79+ tests, Docker deployment, production patterns"

---

## 🎤 **Delivery Tips**

**DO:**
- Speak slowly and clearly
- Use analogies (restaurant, ticket system)
- Draw diagrams if needed
- Admit limitations honestly
- Link to business value
- Show enthusiasm

**DON'T:**
- Rush through explanation
- Use jargon without explaining
- Claim credit for AI code
- Over-engineer answers
- Get defensive

---

## 🔗 **Have Ready**

✅ GitHub link: https://github.com/Muktesh001/MonsoonMesh  
✅ Port 5173 open (can demo if needed)  
✅ Know password: Test@123456  
✅ Explain why you chose each tech  
✅ Have 3 questions ready to ask them  

---

## 📋 **5-Minute Version (If Time is Limited)**

"I built MonsoonMesh, a flood incident management platform.

**What it does**: Field reporters submit incidents with location + photos. Operators see them on a dashboard in real-time. System calculates risk automatically.

**Tech stack**: 
- Frontend: React (what user sees)
- Backend: Express.js (business logic)
- Database: PostgreSQL + PostGIS (storage + geographic queries)
- Real-time: WebSocket (instant updates)
- Background: BullMQ (fetch weather, recalculate risk)
- Deployment: Docker (reproducible)

**Why these choices**:
- React: Popular, component-based
- Express: Lightweight, real-time ready
- PostgreSQL: Strong consistency, geospatial support
- WebSocket: Real-time, not wasteful polling
- BullMQ: Reliable, scalable
- Docker: Easy deployment

**Quality**:
- 79+ tests
- JWT auth + role-based access
- Audit logging
- Production-ready

**Demo**: Can show GitHub with code and architecture."

---

**Good luck tomorrow! You've got this! 💪**

