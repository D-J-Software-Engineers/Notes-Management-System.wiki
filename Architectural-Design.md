Welcome to the Notes-Management-System wiki!
# Notes Management System - System Architecture

## 1. SYSTEM OVERVIEW

### 1.1 Purpose
A web-based notes management system for Ugandan schools following UNEB curriculum, enabling:
- **Admins**: Upload, manage, and approve student registrations
- **Students**: Access, search, and download study materials

### 1.2 Technology Stack
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Backend**: Node.js + Express.js
- **Database**: MongoDB + Mongoose
- **Authentication**: JWT (JSON Web Tokens)
- **File Storage**: Local filesystem
- **Deployment**: Linux server (Ubuntu 24)

---

## 2. ARCHITECTURAL PATTERN

### 2.1 Pattern: MVC (Model-View-Controller) + REST API

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  HTML    │  │   CSS    │  │   JS     │  │ Browser  │   │
│  │ (View)   │  │ (Style)  │  │(Control) │  │ Storage  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↕ HTTP/HTTPS
┌─────────────────────────────────────────────────────────────┐
│                     API GATEWAY LAYER                        │
│                    (Express Middleware)                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   CORS   │  │   CSP    │  │  Auth    │  │  Error   │   │
│  │          │  │          │  │  Check   │  │ Handler  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                      ROUTING LAYER                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  /auth   │  │  /notes  │  │  /users  │  │/subjects │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                    CONTROLLER LAYER                          │
│                  (Business Logic)                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   Auth   │  │   Note   │  │   User   │  │Dashboard │   │
│  │Controller│  │Controller│  │Controller│  │Controller│   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                      MODEL LAYER                             │
│                  (Data Structure)                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                  │
│  │   User   │  │   Note   │  │  Config  │                  │
│  │  Model   │  │  Model   │  │          │                  │
│  └──────────┘  └──────────┘  └──────────┘                  │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                   PERSISTENCE LAYER                          │
│  ┌────────────────────────┐  ┌──────────────────────────┐  │
│  │      MongoDB           │  │   File System            │  │
│  │  (User & Note Data)    │  │   (PDF, DOC files)       │  │
│  └────────────────────────┘  └──────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. DIRECTORY STRUCTURE

```
notes-management-system/
│
├── server/                          # BACKEND
│   ├── server.js                    # Entry point
│   │
│   ├── config/                      # Configuration
│   │   ├── db.js                    # Database connection
│   │   └── config.js                # App settings, UNEB subjects
│   │
│   ├── models/                      # Data Models (Mongoose Schemas)
│   │   ├── User.js                  # User schema
│   │   └── Note.js                  # Note schema
│   │
│   ├── controllers/                 # Business Logic
│   │   ├── authController.js        # Authentication logic
│   │   ├── noteController.js        # Note CRUD logic
│   │   ├── userController.js        # User management logic
│   │   ├── subjectController.js     # Subject logic
│   │   └── dashboardController.js   # Dashboard stats logic
│   │
│   ├── routes/                      # API Routes
│   │   ├── authRoutes.js            # /api/auth/*
│   │   ├── noteRoutes.js            # /api/notes/*
│   │   ├── userRoutes.js            # /api/users/*
│   │   ├── subjectRoutes.js         # /api/subjects/*
│   │   └── dashboardRoutes.js       # /api/dashboard/*
│   │
│   ├── middleware/                  # Middleware Functions
│   │   ├── auth.js                  # JWT verification
│   │   ├── errorHandler.js          # Error handling
│   │   ├── upload.js                # File upload (Multer)
│   │   └── validation.js            # Input validation
│   │
│   └── utils/                       # Utility Functions
│       └── seedDatabase.js          # Create initial admin
│
├── client/                          # FRONTEND
│   ├── pages/                       # HTML Pages
│   │   ├── login.html               # Login page
│   │   ├── register.html            # Student registration
│   │   ├── admin-dashboard.html     # Admin dashboard
│   │   └── student-dashboard.html   # Student dashboard
│   │
│   └── public/                      # Static Assets
│       ├── index.html               # Landing page
│       └── assets/
│           ├── css/                 # Stylesheets
│           ├── js/                  # JavaScript
│           │   ├── auth.js          # Login/register logic
│           │   ├── admin.js         # Admin dashboard logic
│           │   └── student.js       # Student dashboard logic
│           └── images/              # Images
│
├── uploads/                         # File Storage
│   └── notes/
│       ├── o-level/
│       │   ├── s1/
│       │   ├── s2/
│       │   ├── s3/
│       │   └── s4/
│       └── a-level/
│           ├── s5/
│           └── s6/
│
├── .env                             # Environment variables
├── .gitignore                       # Git ignore rules
└── package.json                     # Dependencies
```

---

## 4. DATA FLOW ARCHITECTURE

### 4.1 Student Downloads Note (Example Flow)

```
┌─────────┐
│ Student │
│ Browser │
└────┬────┘
     │
     │ 1. Click "Download" button
     ↓
┌────────────────┐
│  student.js    │
│  (Frontend)    │
└────┬───────────┘
     │
     │ 2. GET /api/notes/:id/download
     │    Headers: { Authorization: "Bearer TOKEN" }
     ↓
┌────────────────┐
│  Express.js    │
│  (Routing)     │
└────┬───────────┘
     │
     │ 3. Route to noteRoutes.js
     ↓
┌────────────────┐
│ auth.js        │ 4. Verify JWT token
│ (Middleware)   │    Extract user ID
└────┬───────────┘
     │
     │ 5. User authenticated
     ↓
┌────────────────┐
│noteController  │ 6. Find note in DB
│.downloadNote() │    Increment download count
└────┬───────────┘
     │
     │ 7. Query MongoDB
     ↓
┌────────────────┐
│   MongoDB      │ 8. Return note metadata
└────┬───────────┘
     │
     │ 9. Get file path
     ↓
┌────────────────┐
│  File System   │ 10. Read file
└────┬───────────┘
     │
     │ 11. Send file as response
     ↓
┌─────────┐
│ Student │ 12. Browser downloads file
│ Browser │
└─────────┘
```

### 4.2 Admin Approves Student (Example Flow)

```
Admin clicks "Approve" 
  ↓
admin.js sends: PUT /api/users/:id/approve
  ↓
auth.js middleware verifies admin token
  ↓
authorize('admin') checks role
  ↓
userController.approveUser()
  ↓
Find user in MongoDB
  ↓
Set isConfirmed = true
  ↓
Save to database
  ↓
Return success response
  ↓
admin.js updates UI
```

---

## 5. COMPONENT RESPONSIBILITIES

### 5.1 Backend Components

#### server.js
```
RESPONSIBILITIES:
- Initialize Express app
- Connect to MongoDB
- Register middleware (CORS, CSP, JSON parser)
- Register routes
- Start HTTP server
- Handle errors

DEPENDENCIES:
- express
- dotenv
- cors
- mongoose
```

#### Models (User.js, Note.js)
```
RESPONSIBILITIES:
- Define data structure (schema)
- Data validation rules
- Password hashing (User only)
- Generate JWT tokens (User only)
- Query methods (findByCredentials, etc.)

DEPENDENCIES:
- mongoose
- bcryptjs (User only)
- jsonwebtoken (User only)
```

#### Controllers
```
RESPONSIBILITIES:
- Handle business logic
- Process requests
- Interact with models
- Return responses
- Error handling

DEPENDENCIES:
- Models (User, Note)
- ErrorResponse class
```

#### Routes
```
RESPONSIBILITIES:
- Define API endpoints
- Map URLs to controllers
- Apply middleware (auth, validation)
- Define HTTP methods (GET, POST, PUT, DELETE)

DEPENDENCIES:
- Controllers
- Middleware (auth, validation)
```

#### Middleware
```
auth.js:
- Verify JWT token
- Extract user from token
- Check if user exists
- Authorize by role (admin/student)

upload.js:
- Handle file uploads (Multer)
- Validate file type
- Limit file size
- Generate unique filenames
- Store in correct folder

validation.js:
- Validate registration input
- Validate login input
- Validate note creation
- Check required fields

errorHandler.js:
- Catch all errors
- Format error responses
- Handle Mongoose errors
- Handle JWT errors
```

### 5.2 Frontend Components

#### HTML Pages
```
RESPONSIBILITIES:
- Minimal structure (just <div id="app"></div>)
- Load JavaScript files
- Load CSS/Bootstrap

PATTERN:
All pages follow same pattern:
1. Minimal HTML
2. Load JavaScript
3. JavaScript builds entire UI
```

#### JavaScript Files

##### auth.js
```
RESPONSIBILITIES:
- Handle login form
- Handle registration form
- Store JWT token
- Redirect based on role
- Check authentication status

API CALLS:
- POST /api/auth/login
- POST /api/auth/register
- GET /api/auth/me
```

##### student.js
```
RESPONSIBILITIES:
- Build student dashboard UI
- Load available notes
- Filter/search notes
- Download notes
- Display stats

API CALLS:
- GET /api/auth/me
- GET /api/notes
- GET /api/notes/recent
- GET /api/notes/popular
- GET /api/notes/:id/download
```

##### admin.js
```
RESPONSIBILITIES:
- Build admin dashboard UI
- Upload notes
- Manage users
- Approve/reject students
- View statistics

API CALLS:
- GET /api/dashboard/stats
- POST /api/notes (upload)
- GET /api/users/pending
- PUT /api/users/:id/approve
- PUT /api/users/:id/reject
- DELETE /api/notes/:id
```

---

## 6. SECURITY ARCHITECTURE

### 6.1 Authentication Flow
```
┌──────────────┐
│ User Login   │
└──────┬───────┘
       │
       │ POST /api/auth/login
       │ { email, password }
       ↓
┌──────────────────────┐
│ authController.login │
└──────┬───────────────┘
       │
       │ 1. Find user by email
       ↓
┌──────────────────────┐
│ User.findByCredentials│
└──────┬───────────────┘
       │
       │ 2. Check isActive
       │ 3. Check isConfirmed
       │ 4. Compare password (bcrypt)
       ↓
┌──────────────────────┐
│ Generate JWT Token   │
│ Payload: {id, role}  │
│ Secret: JWT_SECRET   │
│ Expires: 7 days      │
└──────┬───────────────┘
       │
       │ Return token + user data
       ↓
┌──────────────────────┐
│ Client stores token  │
│ localStorage.setItem │
└──────────────────────┘
```

### 6.2 Authorization Flow
```
Protected Route Request
  ↓
Extract token from header:
"Authorization: Bearer TOKEN"
  ↓
Verify token with JWT_SECRET
  ↓
Extract user ID from token
  ↓
Load user from database
  ↓
Check if user.isActive
  ↓
Attach user to request (req.user)
  ↓
Check role if needed:
authorize('admin') or authorize('student')
  ↓
Allow access to controller
```

### 6.3 Security Layers

```
┌─────────────────────────────────────┐
│  LAYER 1: Content Security Policy  │
│  - Block external scripts           │
│  - Allow only trusted CDNs          │
└─────────────────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│  LAYER 2: CORS Protection          │
│  - Only allow own frontend         │
└─────────────────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│  LAYER 3: JWT Authentication       │
│  - Verify token on every request   │
│  - Check expiration                │
└─────────────────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│  LAYER 4: Role Authorization       │
│  - Admin vs Student permissions    │
└─────────────────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│  LAYER 5: Input Validation         │
│  - Validate all inputs             │
│  - Sanitize data                   │
└─────────────────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│  LAYER 6: Password Hashing         │
│  - Bcrypt with salt (10 rounds)   │
│  - Never store plain passwords     │
└─────────────────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│  LAYER 7: File Upload Validation   │
│  - Check file type                 │
│  - Limit file size                 │
│  - Scan for malware (future)       │
└─────────────────────────────────────┘
```

---

## 7. API ARCHITECTURE

### 7.1 RESTful API Design Principles

```
RESOURCE-BASED URLS:
✓ /api/notes           NOT /api/getNotes
✓ /api/users/:id       NOT /api/user?id=123

HTTP METHODS:
GET    - Read/Retrieve
POST   - Create
PUT    - Update (full)
PATCH  - Update (partial)
DELETE - Delete

RESPONSE FORMAT:
{
  "success": true|false,
  "message": "Optional message",
  "data": { ... },
  "error": "Error message if failed"
}

STATUS CODES:
200 - OK
201 - Created
400 - Bad Request
401 - Unauthorized
403 - Forbidden
404 - Not Found
500 - Server Error
```

### 7.2 Complete API Specification

```
AUTHENTICATION
POST   /api/auth/register    - Register new user
POST   /api/auth/login       - Login user
GET    /api/auth/me          - Get current user
POST   /api/auth/logout      - Logout (client-side)
PUT    /api/auth/password    - Update password

NOTES (All require authentication)
GET    /api/notes                    - Get all notes (with filters)
GET    /api/notes/recent             - Get recent notes
GET    /api/notes/popular            - Get popular notes
GET    /api/notes/:id                - Get single note
GET    /api/notes/:id/download       - Download note file
POST   /api/notes                    - Upload note (admin only)
PUT    /api/notes/:id                - Update note (admin only)
DELETE /api/notes/:id                - Delete note (admin only)

USERS (Admin only)
GET    /api/users                - Get all users
GET    /api/users/pending        - Get pending approvals
GET    /api/users/stats          - Get user statistics
GET    /api/users/:id            - Get single user
POST   /api/users                - Create user
PUT    /api/users/:id            - Update user
PUT    /api/users/:id/approve    - Approve student
PUT    /api/users/:id/reject     - Reject student
PUT    /api/users/:id/activate   - Activate user
PUT    /api/users/:id/deactivate - Deactivate user
DELETE /api/users/:id            - Delete user

SUBJECTS (Authenticated users)
GET    /api/subjects                 - Get all subjects
GET    /api/subjects/level/:level    - Get O-Level or A-Level subjects
GET    /api/subjects/combinations    - Get A-Level combinations

DASHBOARD (Admin only)
GET    /api/dashboard/stats    - Get dashboard statistics
```

---

## 8. DATABASE ARCHITECTURE

### 8.1 Collections

```
USERS COLLECTION
{
  _id: ObjectId,
  name: String,
  email: String (unique, indexed),
  password: String (hashed),
  role: String (admin|student),
  class: String (s1-s6),
  level: String (o-level|a-level),
  combination: String (PCM, BCG, etc.),
  isActive: Boolean,
  isConfirmed: Boolean,
  createdAt: Date,
  updatedAt: Date
}

INDEXES:
- email (unique)
- role
- isConfirmed + role (for pending approvals)

NOTES COLLECTION
{
  _id: ObjectId,
  title: String (indexed),
  description: String,
  subject: String (indexed),
  class: String (indexed),
  level: String (indexed),
  combination: String,
  fileName: String,
  originalFileName: String,
  filePath: String,
  fileSize: Number,
  fileType: String,
  uploadedBy: ObjectId (ref: User),
  downloads: Number,
  views: Number,
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}

INDEXES:
- title, description (text search)
- subject + class + level (filtering)
- createdAt (sorting)
- uploadedBy (population)
```

### 8.2 Data Relationships

```
┌──────────────┐
│     USER     │
│  (Admin/     │
│   Student)   │
└──────┬───────┘
       │
       │ uploadedBy
       │ (One-to-Many)
       ↓
┌──────────────┐
│     NOTE     │
│  (PDF, DOC)  │
└──────────────┘

RELATIONSHIP TYPES:
- One admin uploads many notes
- One note belongs to one uploader
- Students don't own notes (read-only)
```

---

## 9. FILE STORAGE ARCHITECTURE

### 9.1 Storage Structure

```
uploads/
└── notes/
    ├── o-level/
    │   ├── s1/
    │   │   ├── mathematics/
    │   │   ├── english/
    │   │   └── physics/
    │   ├── s2/
    │   ├── s3/
    │   └── s4/
    └── a-level/
        ├── s5/
        │   ├── pcm/
        │   ├── bcg/
        │   └── heg/
        └── s6/

FILE NAMING CONVENTION:
{timestamp}-{random}-{sanitized-original-name}.{ext}
Example: 1707123456789-9876543210-physics-notes.pdf

BENEFITS:
- Organized by level/class
- No filename conflicts
- Easy to locate files
- Can add subject folders later
```

### 9.2 File Upload Flow

```
Admin uploads file
  ↓
Multer middleware
  ↓
Validate file type
(PDF, DOC, DOCX, PPT, PPTX only)
  ↓
Check file size
(Max 10MB)
  ↓
Generate unique filename
  ↓
Determine storage path
(based on level & class)
  ↓
Save to disk
/uploads/notes/{level}/{class}/
  ↓
Create Note record in MongoDB
(store file metadata)
  ↓
Return success response
```

---

## 10. DEPLOYMENT ARCHITECTURE

### 10.1 Production Environment

```
┌─────────────────────────────────────────┐
│         NGINX (Reverse Proxy)           │
│         - SSL/TLS Termination           │
│         - Load Balancing (future)       │
└────────────────┬────────────────────────┘
                 │
                 │ HTTP/HTTPS
                 ↓
┌─────────────────────────────────────────┐
│       Node.js Application (PM2)         │
│       - Express Server                  │
│       - API Endpoints                   │
└────────────────┬────────────────────────┘
                 │
        ┌────────┴────────┐
        │                 │
        ↓                 ↓
┌─────────────┐   ┌──────────────┐
│  MongoDB    │   │ File System  │
│  Database   │   │ /uploads/    │
└─────────────┘   └──────────────┘
```

### 10.2 Environment Variables

```
CRITICAL VARIABLES (.env):
PORT=5000
NODE_ENV=production
MONGODB_URI=mongodb+srv://...
JWT_SECRET=random_secret_key
JWT_EXPIRE=7d
MAX_FILE_SIZE=10485760
UPLOAD_PATH=./uploads
ADMIN_EMAIL=admin@school.com
ADMIN_PASSWORD=secure_password

SECURITY NOTES:
- Never commit .env to Git
- Different .env for dev/prod
- Rotate JWT_SECRET periodically
- Use strong ADMIN_PASSWORD
```

---

## 11. SCALABILITY CONSIDERATIONS

### 11.1 Current Architecture Limits

```
SINGLE SERVER ARCHITECTURE:
- One Node.js instance
- One MongoDB instance
- Local file storage

LIMITATIONS:
- ~1000 concurrent users
- ~10GB file storage
- Single point of failure
```

### 11.2 Future Scaling Path

```
PHASE 1 (Current): Single Server
- Good for 1 school
- Up to 1000 students

PHASE 2: Database Scaling
- MongoDB Atlas (cloud)
- Automatic backups
- Better performance

PHASE 3: File Storage Scaling
- AWS S3 or similar
- Unlimited storage
- CDN for faster downloads

PHASE 4: Application Scaling
- Multiple Node.js instances
- Load balancer (NGINX)
- Redis for sessions

PHASE 5: Multi-School
- Multi-tenancy
- School isolation
- Shared infrastructure
```

---

## 12. DEVELOPMENT WORKFLOW

### 12.1 Development Process

```
1. SETUP
   └─ npm install
   └─ Create .env
   └─ npm run seed (create admin)

2. DEVELOPMENT
   └─ npm run dev (auto-restart)
   └─ Test in browser
   └─ Check console for errors

3. TESTING
   └─ Test all API endpoints
   └─ Test admin dashboard
   └─ Test student dashboard
   └─ Test on Android
   └─ Test on Windows

4. DEPLOYMENT
   └─ Set NODE_ENV=production
   └─ npm start
   └─ Configure NGINX
   └─ Enable HTTPS
```

### 12.2 Code Organization Principles

```
SEPARATION OF CONCERNS:
✓ Routes handle HTTP
✓ Controllers handle logic
✓ Models handle data
✓ Middleware handles cross-cutting

DRY (Don't Repeat Yourself):
✓ Reuse validation functions
✓ Reuse error handling
✓ Centralize config

SINGLE RESPONSIBILITY:
✓ Each file has one job
✓ Each function has one purpose
✓ Each route handles one endpoint

MINIMAL DEPENDENCIES:
✓ Only import what's needed
✓ Avoid circular dependencies
✓ Keep modules independent
```

---

## 13. MONITORING & MAINTENANCE

### 13.1 What to Monitor

```
APPLICATION HEALTH:
- Server uptime
- Response times
- Error rates
- Memory usage

DATABASE HEALTH:
- Query performance
- Connection pool
- Storage usage
- Backup status

FILE STORAGE:
- Disk space
- Upload failures
- File integrity

USER ACTIVITY:
- Active users
- Failed logins
- Download counts
- Popular notes
```

### 13.2 Regular Maintenance Tasks

```
DAILY:
- Check server logs
- Monitor disk space
- Review error logs

WEEKLY:
- Database backup
- Review pending approvals
- Clean up inactive accounts

MONTHLY:
- Update dependencies
- Review security logs
- Performance optimization
- Clear old logs
```

---

## 14. SUMMARY

This architecture provides:

✅ **Scalability**: Can grow from 1 school to many
✅ **Security**: Multiple security layers
✅ **Maintainability**: Clear separation of concerns
✅ **Performance**: Optimized for speed
✅ **Flexibility**: Easy to add features
✅ **Reliability**: Error handling at every layer

**Key Architectural Decisions:**
1. MVC pattern for organization
2. REST API for communication
3. JWT for authentication
4. Local storage for files (scalable to cloud)
5. Approval system for security
6. Role-based access control
