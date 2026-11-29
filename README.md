# EduLearn LMS - Enterprise Backend REST API

[![Live Deployment](https://img.shields.io/badge/Live_API-Vercel_Deployed-success?logo=vercel)](https://midterm-lms-project-mocha.vercel.app/)
[![Node.js Version](https://img.shields.io/badge/Node.js-v20%2B-green?logo=node.js)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-v4.21-lightgrey?logo=express)](https://expressjs.com/)
[![MongoDB Atlas](https://img.shields.io/badge/MongoDB-Atlas_Mongoose-brightgreen?logo=mongodb)](https://www.mongodb.com/atlas)
[![Cloudinary](https://img.shields.io/badge/Media-Cloudinary_SDK-blue?logo=cloudinary)](https://cloudinary.com/)
[![Architecture](https://img.shields.io/badge/Architecture-Clean_Layered_Services-orange)](https://github.com/BasitHussain79/BE_BanoQabil)

A production-grade, modular Learning Management System (LMS) backend RESTful API built with **Node.js, Express (ES Modules), MongoDB Atlas, Nodemailer (Gmail SMTP), and Cloudinary**. 

Developed as part of the **Bano Qabil Backend Web Development Midterm Evaluation**, strictly following the clean enterprise layered architecture demonstrated in [`BE_BanoQabil/be`](https://github.com/BasitHussain79/BE_BanoQabil/tree/project01/be).

---

## 🌐 Live Cloud Deployment (Vercel)

The backend is fully deployed, connected to MongoDB Atlas, and operational on Vercel:

| Resource | URL | Status |
| :--- | :--- | :--- |
| **Live Dashboard** | [https://midterm-lms-project-mocha.vercel.app/](https://midterm-lms-project-mocha.vercel.app/) | `200 OK` |
| **API Health Check** | [https://midterm-lms-project-mocha.vercel.app/health](https://midterm-lms-project-mocha.vercel.app/health) | `200 OK` |
| **Course Catalog API** | [https://midterm-lms-project-mocha.vercel.app/api/v1/courses](https://midterm-lms-project-mocha.vercel.app/api/v1/courses) | `200 OK` |
| **GitHub Repository** | [https://github.com/Ayyan24/Midterm-Lms-Project-](https://github.com/Ayyan24/Midterm-Lms-Project-) | Active |

---

## 📌 Midterm Project Submission Deliverables

1. **Postman Collection:** [`EduLearn_LMS_Postman_Collection.json`](EduLearn_LMS_Postman_Collection.json) — Streamlined 9-request collection organized by module with automated JWT token handling.
2. **Technical Overview:** [`PROJECT_OVERVIEW.md`](PROJECT_OVERVIEW.md) — Comprehensive technical specification, database ERD, route matrix, and presentation guide.

---

## 🔄 System Architecture

The project strictly follows the clean separation of concerns:

```mermaid
graph TD
    Client["Client / Postman Request"]
    RateLimit["Rate Limiter (Max 300 req/min)"]
    Router["Express Router (/src/routes)"]
    Validator["express-validator Rules"]
    Controller["HTTP Controller (/src/controllers/http.js)"]
    Service["Domain Service Layer (/src/services)"]
    DB[("MongoDB Atlas Database")]
    Cloudinary["Cloudinary Media Storage"]
    SMTP["Gmail SMTP (Nodemailer OTP)"]

    Client --> RateLimit
    RateLimit --> Router
    Router --> Validator
    Validator --> Controller
    Controller --> Service
    Service --> DB
    Service --> Cloudinary
    Service --> SMTP
```

---

## 📂 Project Structure

```text
mid term project/
├── .env                              # Private environment variables (gitignored)
├── .env.example                      # Template environment variables
├── .gitignore                        # Git ignore file
├── package.json                      # ES Modules ("type": "module") with native node --watch
├── vercel.json                       # Vercel serverless deployment routing
├── PROJECT_OVERVIEW.md               # Midterm Technical Overview
├── EduLearn_LMS_Postman_Collection.json # Complete Postman test collection
├── api/
│   └── index.js                      # Vercel serverless entrypoint handler
└── src/
    ├── app.js                        # Express factory (createApp), CORS & routes mounting
    ├── server.js                     # Server startup, MongoDB connection & graceful shutdown
    ├── config/
    │   ├── adapter.js                # Nodemailer SMTP & Cloudinary stream adapters
    │   └── env.js                    # Environment validation with safe fallbacks
    ├── controllers/
    │   └── http.js                   # respond translator from HTTP to domain services
    ├── middleware/
    │   ├── auth.js                   # JWT protect and RBAC authorize middleware
    │   ├── error.js                  # Central error handling & in-memory rate limiter
    │   └── upload.js                 # Multer memory buffer upload
    ├── models/
    │   ├── user/index.js             # User model with Bcrypt & HMAC OTP hashes
    │   ├── course/index.js           # Course model with lectures & virtual reviews
    │   ├── enrollment/index.js       # Enrollment model with dynamic progress tracking
    │   └── review/index.js           # Review model with averageRating aggregate hook
    ├── routes/
    │   ├── auth/index.js             # /api/v1/auth (signup, verify, login, send-otp, me)
    │   ├── course/index.js           # /api/v1/courses (CRUD, catalog, filter, publish)
    │   ├── enrollment/index.js       # /api/v1/enrollments (enroll, progress, dashboard)
    │   └── review/index.js           # /api/v1/reviews (add review, get course reviews)
    ├── services/
    │   ├── auth/index.js             # Auth business rules, OTP hashing & JWT signing
    │   ├── course/index.js           # Course business logic & Cloudinary uploads
    │   ├── enrollment/index.js       # Enrollment & progress percentage calculation
    │   └── review/index.js           # Review validation & rating calculations
    ├── utils/
    │   ├── errors.js                 # AppError, assert helper, and publicUser mapper
    │   └── otp.js                    # makeOtp and hashOtp (HMAC-SHA256)
    └── validators/
        └── index.js                  # express-validator rule sets
```

---

## 🚀 Quickstart Guide (Run Locally)

### 1. Installation
Clone the repository and install dependencies:
```bash
git clone https://github.com/Ayyan24/Midterm-Lms-Project-.git
cd Midterm-Lms-Project-
npm install
```

### 2. Environment Configuration
Create a `.env` file in the root directory (refer to `.env.example`):
```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.p9sxxna.mongodb.net/edulearn_lms?retryWrites=true&w=majority
JWT_SECRET=your_jwt_secret_min_32_characters_long_key
OTP_SECRET=your_otp_secret_min_32_characters_long_key

# SMTP Configuration (Gmail)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_gmail_app_password
MAIL_FROM=your_email@gmail.com

# Cloudinary Configuration
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

### 3. Run the Server
```bash
# Development mode with live file watching
npm run dev

# Or standard production mode
npm start
```
Server runs on: `http://localhost:5000`

---

## 📡 API Route Matrix

| Module | Method | Endpoint | Access | Description |
|---|---|---|---|---|
| **Auth** | `POST` | `/api/v1/auth/signup` | Public | Register user, hash password, and send OTP |
| **Auth** | `POST` | `/api/v1/auth/verify` | Public | Verify 6-digit OTP code |
| **Auth** | `POST` | `/api/v1/auth/send-otp` | Public | Send fresh OTP to user email via Gmail SMTP |
| **Auth** | `POST` | `/api/v1/auth/login` | Public | Authenticate credentials and return signed JWT |
| **Auth** | `GET` | `/api/v1/auth/me` | Private | Retrieve authenticated user profile |
| **Courses** | `POST` | `/api/v1/courses` | Instructor, Admin | Create course with Cloudinary thumbnail & syllabus |
| **Courses** | `GET` | `/api/v1/courses` | Public | Browse catalog with search, filter, and pagination |
| **Courses** | `GET` | `/api/v1/courses/:id` | Public | Fetch single course details with lectures |
| **Enrollments** | `POST` | `/api/v1/enrollments/:courseId` | Student, User | Enroll in a published course |
| **Enrollments** | `GET` | `/api/v1/enrollments/my` | Student, User | Get student dashboard with lecture progress % |
| **Enrollments** | `PATCH` | `/api/v1/enrollments/:courseId/progress` | Student, User | Mark lecture completed and recalculate progress % |
| **Reviews** | `POST` | `/api/v1/reviews/:courseId` | Student, User | Submit 5-star rating (triggers rating rollup) |
| **Reviews** | `GET` | `/api/v1/reviews/course/:courseId` | Public | Get verified reviews for a course |

---

## 🎯 Testing with Postman

1. Open **Postman** and click **Import**.
2. Select [`EduLearn_LMS_Postman_Collection.json`](EduLearn_LMS_Postman_Collection.json).
3. The collection has a `baseUrl` variable default set to `http://localhost:5000/api/v1` (or change to `https://midterm-lms-project-mocha.vercel.app/api/v1` for live testing).
4. Run requests in sequential order:
   - **1. Signup / Register** ➔ Saves user and delivers OTP to Gmail.
   - **2. Verify OTP** ➔ Activates the account.
   - **3. Login** ➔ Automatically captures JWT Bearer token into `{{token}}`.
   - **4. Create Course** ➔ Instructor creates course with thumbnail.
   - **5. Get Courses** ➔ Public catalog listing.
   - **6. Enroll in Course** ➔ Student joins course.
   - **7. Track Progress** ➔ Real-time completion calculation.
   - **8. Submit Review** ➔ Triggers MongoDB aggregate average calculation.
