# 🏗️ Nsoma DigLibs - Architectural Design

This document outlines the core architecture, data isolation strategy, and key technical flows of the **Nsoma DigLibs** platform.

---

## 1. High-Level System Architecture
Nsoma DigLibs follows a classic **Full-Stack Monolithic** architecture with a focus on multi-tenant data isolation.

```mermaid
graph TD
    User((User)) -->|HTTPS| Frontend[Frontend: HTML/CSS/JS]
    Frontend -->|REST API| Backend[Backend: Node.js/Express]
    Backend -->|Sequelize ORM| DB[(Database: SQLite/Postgres)]
    Backend -->|Local FS| Storage[Uploads: Notes/Resources]
    
    subgraph "Backend Services"
        Auth[Auth Service]
        Admin[Admin Service]
        School[School Management]
        Notify[Notification Engine]
    end
```

---

## 2. Multi-Tenancy Model (Data Isolation)
The system uses a **Shared Database, Shared Schema** multi-tenancy model. Isolation is enforced at the application level via the `schoolId` field on all academic models.

```mermaid
graph LR
    subgraph "Global Layer"
        SA[Super Admin]
    end

    subgraph "School A (Tenant 1)"
        AdminA[School Admin]
        StudentA[Student]
        DataA[Subjects / Notes / Users]
    end

    subgraph "School B (Tenant 2)"
        AdminB[School Admin]
        StudentB[Student]
        DataB[Subjects / Notes / Users]
    end

    SA -->|Manage| SchoolA
    SA -->|Manage| SchoolB
    
    StudentA -.->|Blocked| DataB
    StudentB -.->|Blocked| DataA
```

---

## 3. Secure Registration Flow (Invite Codes)
Instead of a public dropdown, the system uses a secure "Invite-First" registration flow.

```mermaid
sequenceDiagram
    participant S as Student
    participant C as Registration Page
    participant B as Backend API
    participant D as Database

    S->>C: Enters Invite Code (e.g. ABC123)
    C->>B: GET /registration-data?code=ABC123
    B->>D: Verify code exists
    D-->>B: Found School (Midland High)
    B-->>C: Return School Data (Subjects/Streams)
    C->>S: Show relevant O/A-Level Subjects
    S->>C: Submit Registration Form
    C->>B: POST /register (inc. code)
    B->>D: Create User (isConfirmed: false)
    B-->>S: "Pending Admin Approval"
```

---

## 4. Database Schema (Core Relationships)
The following diagram shows the primary relationships between the core entities.

```mermaid
erDiagram
    SCHOOL ||--o{ USER : "has"
    SCHOOL ||--o{ SUBJECT : "has"
    SCHOOL ||--o{ STREAM : "has"
    
    USER ||--o{ NOTE : "uploads/views"
    USER ||--o{ QUIZ : "manages"
    USER ||--o{ NOTIFICATION : "receives"
    
    SUBJECT ||--o{ NOTE : "categorizes"
    SUBJECT ||--o{ QUIZ : "categorizes"
    
    USER {
        string name
        string email
        string role
        string schoolId
        boolean isConfirmed
    }
    
    SCHOOL {
        string name
        string slug
        string registrationCode
        date subscriptionExpiresAt
    }
```

---

## 5. Automated Notification Engine
The system uses a non-blocking notification service to alert students of new content.

```mermaid
graph TD
    Teacher[Teacher/Admin] -->|Uploads Content| API[Backend API]
    API -->|Save Record| DB[(Database)]
    API -->|Trigger| Notify[Notification Service]
    
    subgraph "Notification Service"
        Filter{Filter Students}
        Filter -->|School Match| Match[Target School]
        Match -->|Class/Stream Match| Targets[Target Students]
    end
    
    Targets -->|Bulk Create| NoteDB[(Notification Records)]
    NoteDB -->|Real-time Badge| Student[Student Dashboard]
```

---

## 6. Security Layer
- **RBAC (Role-Based Access Control):** Permissions are strictly enforced at the route level using roles (`super_admin`, `school_admin`, `teacher`, `student`).
- **Super Admin Privilege:** A special guard allows Super Admins to bypass standard school-scoping for platform oversight.
- **Service Window Middleware:** All API requests are passed through a service window check to ensure school activation status.
