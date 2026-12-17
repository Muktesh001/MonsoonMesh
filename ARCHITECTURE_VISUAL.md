# MonsoonMesh - Visual Architecture Guide

---

## 🎨 **System Architecture (Visual)**

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER BROWSER (Windows/Mac/Phone)         │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │            React Frontend (http://localhost:5173)          │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │ │
│  │  │  Login   │  │Dashboard │  │Incidents │  │Analytics │  │ │
│  │  │  Page    │  │  Page    │  │  Page    │  │  Page    │  │ │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │ │
│  │       ↓            ↓            ↓             ↓            │ │
│  │  User fills form, clicks buttons, sees results            │ │
│  └────────────────────┬──────────────────────────────────────┘ │
└─────────────────────────┼────────────────────────────────────────┘
                          │
                          │ HTTP + WebSocket
                          │ (api/incidents, api/auth, etc.)
                          ↓
         ┌────────────────────────────────────────────┐
         │   Express.js API Server                     │
         │   (http://localhost:4000)                   │
         │   ┌──────────────────────────────────────┐  │
         │   │ Endpoints (30+)                      │  │
         │   │ - POST /auth/login                   │  │
         │   │ - GET /incidents                     │  │
         │   │ - POST /incidents                    │  │
         │   │ - PATCH /incidents/:id/status        │  │
         │   │ - GET /data/weather                  │  │
         │   │ - GET /data/risk-assessments         │  │
         │   │ - POST /data/ingest-weather          │  │
         │   │ - etc...                             │  │
         │   └──────────────────────────────────────┘  │
         │                                             │
         │   ┌──────────────────────────────────────┐  │
         │   │ Middleware                           │  │
         │   │ - Authentication (JWT verify)        │  │
         │   │ - Authorization (role check)         │  │
         │   │ - Validation (Zod schemas)           │  │
         │   │ - Logging (Winston)                  │  │
         │   │ - Error handling                     │  │
         │   └──────────────────────────────────────┘  │
         │                                             │
         │   ┌──────────────────────────────────────┐  │
         │   │ Services (Business Logic)            │  │
         │   │ - Risk calculation                   │  │
         │   │ - Duplicate detection                │  │
         │   │ - Weather data ingestion             │  │
         │   │ - Incident status workflows          │  │
         │   │ - WebSocket broadcasting             │  │
         │   └──────────────────────────────────────┘  │
         │            ↓     ↓     ↓      ↓             │
         └────────────┼─────┼─────┼──────┼─────────────┘
                      │     │     │      │
                      │     │     │      │
        ┌─────────────┘     │     │      └──────────────┐
        │                   │     │                     │
        ↓                   ↓     ↓                     ↓
   ┌────────────┐   ┌────────────┐   ┌──────────┐  ┌──────────┐
   │PostgreSQL  │   │   Redis    │   │ BullMQ   │  │External  │
   │ Database   │   │  (Cache)   │   │ (Queue)  │  │  APIs    │
   │            │   │            │   │          │  │          │
   │ Tables:    │   │ - Sessions │   │ - Jobs   │  │ - IMD    │
   │ - users    │   │ - Cache    │   │ - Tasks  │  │ - NASA   │
   │ - incidents│   │ - TTL 5min │   │ - Retries│  │ -OpenWx  │
   │ - zones    │   │            │   │          │  │          │
   │ - risk     │   └────────────┘   └──────────┘  └──────────┘
   │ - audit    │         ↑                ↓            ↑
   │            │         │          ┌─────────────┐    │
   └────────────┘         │          │   BullMQ    │    │
                          │          │   Worker    │    │
                          │          │             │    │
                          │          │ Every 5 min:│    │
                          │          │ - Fetch     │────┼─→
                          │          │   weather   │    │
                          └──────────┤ Every 10m: │    │
                                     │ - Recalc   │────┼─→
                                     │   risk     │    │
                                     └─────────────┘    │
                                                        │
                                     (Results stored
                                      in database
                                      and broadcast
                                      to users)
```

---

## 🔄 **User Flow (Step by Step)**

### **Scenario: Creating an Incident**

```
┌─────────────────────────────────────────────────────────────────┐
│ STEP 1: USER FILLS FORM (Frontend)                              │
│ ┌───────────────────────────────────────────────────────────┐   │
│ │ Title: "Waterlogging near station"                        │   │
│ │ Location: 73.85°E, 18.52°N                               │   │
│ │ Severity: HIGH                                            │   │
│ │ Description: "Road blocked, water 2 feet high"           │   │
│ │ Photo: [upload image]                                    │   │
│ │ [SUBMIT BUTTON]                                          │   │
│ └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 2: FRONTEND VALIDATION (React)                            │
│ ┌───────────────────────────────────────────────────────────┐   │
│ │ ✓ All fields filled?                                      │   │
│ │ ✓ Location is valid lat/long?                            │   │
│ │ ✓ File size < 5MB?                                       │   │
│ │ ✓ File is image (JPEG/PNG/WEBP)?                         │   │
│ │ If error, show message and stop                          │   │
│ │ If valid, continue...                                    │   │
│ └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 3: SEND TO BACKEND (HTTP POST)                            │
│ ┌───────────────────────────────────────────────────────────┐   │
│ │ POST /api/incidents                                       │   │
│ │ Headers: {Authorization: "Bearer <JWT token>"}           │   │
│ │ Body: {                                                  │   │
│ │   title: "Waterlogging...",                             │   │
│ │   location: {lat: 18.52, lon: 73.85},                   │   │
│ │   severity: "HIGH",                                     │   │
│ │   description: "...",                                   │   │
│ │   file: <binary image data>                             │   │
│ │ }                                                       │   │
│ └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 4: BACKEND RECEIVES REQUEST (Express.js)                  │
│ ┌───────────────────────────────────────────────────────────┐   │
│ │ 1. Check if JWT token valid → ✓ Valid                    │   │
│ │ 2. Extract user from token → user_id: 123, role: REPORTER│  │
│ │ 3. Validate data with Zod schema → ✓ Valid format       │   │
│ │ 4. Check if user allowed → ✓ FIELD_REPORTER can create │   │
│ │ 5. Verify image file → ✓ Is JPEG, 2.3MB                │   │
│ │ If any check fails, return 400/401/403 error             │   │
│ │ All pass, continue...                                    │   │
│ └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 5: SAVE TO DATABASE (PostgreSQL)                          │
│ ┌───────────────────────────────────────────────────────────┐   │
│ │ START TRANSACTION                                        │   │
│ │                                                          │   │
│ │ INSERT INTO incidents (                                 │   │
│ │   reporter_id: 123,                                     │   │
│ │   title: "Waterlogging...",                             │   │
│ │   location: POINT(73.85, 18.52),                        │   │
│ │   severity: 'HIGH',                                     │   │
│ │   status: 'PENDING_VERIFICATION'                        │   │
│ │ ) RETURNING incident_id;                                │   │
│ │                                                          │   │
│ │ → incident_id = 999                                     │   │
│ │                                                          │   │
│ │ INSERT INTO incident_events (                           │   │
│ │   incident_id: 999,                                     │   │
│ │   event_type: 'SUBMITTED'                               │   │
│ │ );                                                       │   │
│ │                                                          │   │
│ │ COMMIT TRANSACTION                                      │   │
│ │                                                          │   │
│ │ ✓ Incident saved                                        │   │
│ └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 6: SAVE IMAGE TO DISK                                     │
│ ┌───────────────────────────────────────────────────────────┐   │
│ │ Filename: a7c3-9e21-11ef-b4a2.jpg (random UUID)         │   │
│ │ Stored at: /uploads/a7c3-9e21-11ef-b4a2.jpg             │   │
│ │ Metadata saved in database                               │   │
│ │ ✓ File saved                                             │   │
│ └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 7: LOG TO AUDIT TRAIL                                     │
│ ┌───────────────────────────────────────────────────────────┐   │
│ │ INSERT INTO audit_logs (                                │   │
│ │   actor_id: 123,                                        │   │
│ │   action: 'INCIDENT_CREATED',                           │   │
│ │   entity_id: 999,                                       │   │
│ │   timestamp: now(),                                     │   │
│ │   details: {...}                                        │   │
│ │ );                                                      │   │
│ │ ✓ Logged                                                │   │
│ └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 8: SEND RESPONSE TO FRONTEND (HTTP 201)                   │
│ ┌───────────────────────────────────────────────────────────┐   │
│ │ {                                                        │   │
│ │   "incident": {                                          │   │
│ │     "id": 999,                                           │   │
│ │     "title": "Waterlogging...",                          │   │
│ │     "status": "PENDING_VERIFICATION",                    │   │
│ │     "created_at": "2026-11-10T14:30:00Z"                │   │
│ │   }                                                      │   │
│ │ }                                                        │   │
│ └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 9: REAL-TIME BROADCAST (WebSocket)                        │
│ ┌───────────────────────────────────────────────────────────┐   │
│ │ Backend broadcasts to all connected operators:           │   │
│ │ {                                                        │   │
│ │   "event": "incident.created",                           │   │
│ │   "incident_id": 999,                                    │   │
│ │   "title": "Waterlogging...",                            │   │
│ │   "severity": "HIGH",                                    │   │
│ │   "location": {lat: 18.52, lon: 73.85}                  │   │
│ │ }                                                        │   │
│ │                                                          │   │
│ │ All connected dashboards update instantly!               │   │
│ │ No page refresh needed                                   │   │
│ └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 10: TRIGGER BACKGROUND ANALYSIS                           │
│ ┌───────────────────────────────────────────────────────────┐   │
│ │ Backend adds message to BullMQ queue:                    │   │
│ │ "Analyze incident 999"                                  │   │
│ │                                                          │   │
│ │ Background worker picks up task                          │   │
│ │ - Find similar incidents (duplicates?)                   │   │
│ │ - Run risk calculation                                   │   │
│ │ - Store results                                          │   │
│ │ - Broadcast updates to dashboard                         │   │
│ └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 11: FRONTEND RECEIVES RESPONSE                            │
│ ┌───────────────────────────────────────────────────────────┐   │
│ │ ✓ Shows "Incident created successfully"                 │   │
│ │ ✓ Refreshes incidents list                               │   │
│ │ ✓ New incident appears at top with HIGH severity         │   │
│ │ ✓ Map updates showing new incident marker                │   │
│ │ ✓ WebSocket keeps updates flowing                        │   │
│ └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘

TOTAL TIME: ~200ms (from click to dashboard update)
```

---

## 🔐 **Security Layers (Visual)**

```
┌──────────────────────────────────┐
│   Browser (Untrusted Input)      │  ← Hacker could send anything
└──────────────┬───────────────────┘
               │
               ↓
┌──────────────────────────────────┐
│  Layer 1: Frontend Validation    │  ← Reject bad data early
│  - Required fields check         │  - File size limit
│  - Email format check            │  - Image MIME type
│  - Location lat/long check       │
└──────────────┬───────────────────┘
               │
               ↓
┌──────────────────────────────────┐
│  Layer 2: JWT Verification       │  ← Prove user identity
│  - Check token exists            │  - Verify signature
│  - Check expiry (8 hours)        │  - Extract user_id + role
└──────────────┬───────────────────┘
               │
               ↓
┌──────────────────────────────────┐
│  Layer 3: Authorization Check    │  ← Enforce permissions
│  - Is user FIELD_REPORTER?       │  - Can they create incidents?
│  - Is user OPERATOR?             │  - Can they change status?
│  - Is user ADMIN?                │
└──────────────┬───────────────────┘
               │
               ↓
┌──────────────────────────────────┐
│  Layer 4: Data Validation        │  ← Check all business rules
│  - Zod schema validation         │  - Title 4-160 chars
│  - Location within city          │  - Severity in enum
│  - Incident status transitions   │
└──────────────┬───────────────────┘
               │
               ↓
┌──────────────────────────────────┐
│  Layer 5: File Validation        │  ← Ensure safe files
│  - File size < 5MB               │  - Magic bytes check (JPEG/PNG)
│  - MIME type check               │  - Scan for malware
└──────────────┬───────────────────┘
               │
               ↓
┌──────────────────────────────────┐
│  Layer 6: Database Constraints   │  ← Enforce at DB level
│  - Foreign key checks            │  - Unique constraints
│  - NOT NULL constraints          │
└──────────────┬───────────────────┘
               │
               ↓
┌──────────────────────────────────┐
│  Stored in Database Securely     │
│  - Password hashed (bcrypt)      │
│  - Audit trail logged            │
│  - Data encrypted at rest        │
└──────────────────────────────────┘
```

---

## 📊 **Role-Based Access Control (Visual)**

```
┌─────────────────────────────────────────────────────────────┐
│                       FIELD_REPORTER                        │
├─────────────────────────────────────────────────────────────┤
│ Can Do:                          | Cannot Do:               │
│ ✓ Create incident               | ✗ Change incident status │
│ ✓ Upload evidence photos        | ✗ See others' incidents  │
│ ✓ See own incidents timeline    | ✗ Modify others' reports │
│ ✓ View risk map (read-only)    | ✗ Delete incidents       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                        OPERATOR                             │
├─────────────────────────────────────────────────────────────┤
│ Can Do:                          | Cannot Do:               │
│ ✓ View all incidents            | ✗ Create incidents       │
│ ✓ Change incident status        | ✗ Delete data            │
│ ✓ See incident evidence         | ✗ Access audit logs      │
│ ✓ View analytics + maps         | ✗ Delete audit logs      │
│ ✓ Trigger data ingestion        | ✗ User management        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                         ADMIN                               │
├─────────────────────────────────────────────────────────────┤
│ Can Do:                          | Cannot Do:               │
│ ✓ Everything operators can do   | ✗ Direct database access │
│ ✓ Manage users (create, delete) | (would bypass audit)     │
│ ✓ View audit logs               |                          │
│ ✓ Configure system settings     |                          │
│ ✓ Run maintenance tasks         |                          │
└─────────────────────────────────────────────────────────────┘
```

---

## ⚡ **Background Job Flow (Visual)**

```
┌──────────────────────────────────────────────────────────────┐
│                    BullMQ Job Scheduler                      │
└──────────────────────────────────────────────────────────────┘
              │
              ├─ Every 5 minutes ─→ ┌──────────────────┐
              │                     │ Fetch Weather    │
              │                     │ - Call IMD API   │
              │                     │ - Call NASA API  │
              │                     │ - Store in DB    │
              │                     │ - Cache for 5min │
              │                     └──────────────────┘
              │
              └─ Every 10 minutes ─→ ┌──────────────────┐
                                     │ Recalculate Risk │
                                     │ - For each zone  │
                                     │ - Use formula:   │
                                     │   risk = (       │
                                     │     rainfall*0.3 │
                                     │     + incidents*0.2
                                     │     + ...        │
                                     │   )              │
                                     │ - Store result   │
                                     │ - Broadcast      │
                                     └──────────────────┘

If Job Fails:
  ↓
┌──────────────────────────────────────┐
│ BullMQ Automatic Retry               │
│ Attempt 1: Wait 5 seconds → Retry   │
│ Attempt 2: Wait 30 seconds → Retry  │
│ Attempt 3: Wait 2 mins → Retry      │
│ Attempt 4: Wait 10 mins → Give up   │
│ (Log error, alert admin)             │
└──────────────────────────────────────┘
```

---

## 🔄 **Incident Status State Machine**

```
                       ┌─────────────────┐
                       │   SUBMITTED     │ (New incident)
                       └────────┬────────┘
                                │
                                │ Operator reviews
                                ↓
                       ┌─────────────────┐
                       │  PROCESSING     │ (System analyzing)
                       └────────┬────────┘
                                │
                    ┌───────────┴───────────┐
                    │                       │
              (Legit)│               │(Spam/Duplicate)
                    ↓               ↓
        ┌─────────────────┐  ┌──────────────┐
        │  VERIFIED       │  │  REJECTED    │
        └────────┬────────┘  └──────────────┘
                 │
              Assign│
                 │
                 ↓
        ┌─────────────────┐
        │   ASSIGNED      │ (Team assigned)
        └────────┬────────┘
                 │
              Work│
                 │
                 ↓
        ┌─────────────────┐
        │  IN_PROGRESS    │ (Team working)
        └────────┬────────┘
                 │
             Finish│
                 │
                 ↓
        ┌─────────────────┐
        │  RESOLVED       │ (Problem fixed)
        └────────┬────────┘
                 │
              Issue│found
             again?│
                 │
                 ↓
        ┌─────────────────┐
        │  REOPENED       │
        └────────┬────────┘
                 │
              Work│
                 │
                 ↓ (back to IN_PROGRESS)
```

---

## 📱 **Frontend Component Hierarchy**

```
App
├── Layout/AppShell
│   ├── Sidebar (Navigation)
│   │   ├── Logo
│   │   ├── Menu Items
│   │   └── User Profile
│   │
│   └── Main Content
│       └── Router (shows different pages)
│           ├── LoginPage
│           │   ├── Email Input
│           │   ├── Password Input
│           │   └── Login Button
│           │
│           ├── Dashboard (OverviewPage)
│           │   ├── StatCard (Total Incidents)
│           │   ├── StatCard (Verified)
│           │   ├── StatCard (Unresolved)
│           │   ├── RecentIncidentsList
│           │   └── RiskDistributionChart
│           │
│           ├── Incidents (IncidentsPage)
│           │   ├── Filter Bar (Status, Severity)
│           │   ├── SearchBox
│           │   ├── CreateButton
│           │   ├── IncidentsList
│           │   │   └── IncidentCard (each)
│           │   │       ├── Title
│           │   │       ├── Status Badge
│           │   │       ├── Severity Badge
│           │   │       └── Location
│           │   │
│           │   ├── IncidentDetail (Modal)
│           │   │   ├── Info Panel
│           │   │   ├── Timeline
│           │   │   ├── Evidence Gallery
│           │   │   ├── Related Incidents
│           │   │   └── Status Change Dropdown
│           │   │
│           │   └── CreateIncidentModal
│           │       ├── Title Input
│           │       ├── Location Picker
│           │       ├── Description
│           │       ├── Severity Selector
│           │       ├── File Upload
│           │       └── Submit Button
│           │
│           ├── Map (LiveMapPage)
│           │   ├── MapLibre GL Map
│           │   │   ├── Zone Polygons (colored by risk)
│           │   │   ├── Incident Markers
│           │   │   └── Legend
│           │   │
│           │   └── Side Panel (Incident Details)
│           │
│           └── Analytics (AnalyticsPage)
│               ├── Trends Chart (incidents over time)
│               ├── Response Time Chart
│               ├── Risk Distribution Chart
│               └── Zone Risk Table
```

---

**Save this file and reference it during interview! You've got this! 💪**

