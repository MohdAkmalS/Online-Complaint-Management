🛠 Online Complaint Management System

A comprehensive Online Complaint Management System built using modern web technologies to efficiently handle user complaints with real-time tracking, and admin insights.

🚀 Features
💬 User Features

Chat-Based Complaint Submission
Submit complaints using natural language

Complaint Tracking Dashboard
Track complaint status and resolution progress in real time.

Feedback & Rating System
Rate and provide feedback after complaint resolution.

Email & SMS Notifications
Receive automatic updates on complaint status changes.

🧑‍💼 Admin & Staff Features

Admin Dashboard
Centralized dashboard to manage all complaints.

Auto-Generated Reports
Weekly/monthly reports.

Team Collaboration Panel
Multiple staff members can work together on complaints.

🛠 Tech Stack
Frontend

Vite – Fast build tool and dev server
React 18 – Modern UI with hooks
Tailwind CSS – Utility-first styling
React Router – Client-side routing
Axios – API communication
React Hook Form – Form handling
React Hot Toast – Notifications
Lucide React – Icons
Recharts – Charts & analytics

Backend

Node.js – JavaScript runtime
Express.js – Backend framework
MongoDB – NoSQL database
Mongoose – MongoDB ODM
JWT – Authentication & authorization
Bcrypt – Password hashing
Nodemailer – Email service

📦 Installation & Setup
Prerequisites

Node.js v16 or higher

MongoDB (Local or Cloud)

Email service credentials (Gmail recommended)

Clone the Repository
git clone <repository-url>
cd complaint-management-system

Install Dependencies
Install root dependencies
npm install

Install all dependencies (root, server, client)
npm run install-all

⚙ Environment Configuration
Server Environment

Create a server/.env file:

# Server Configuration
PORT=5000
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/complaint-management

# JWT
JWT_SECRET=your-super-secret-jwt-key

# Client URL
CLIENT_URL=http://localhost:5173

# Email Configuration (Gmail)
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password

▶️ Running the Application
Development Mode (Frontend + Backend)
npm run dev

Run Individually
Backend
npm run server

Frontend
npm run client

🌐 Access URLs

Frontend: http://localhost:5173

Backend API: http://localhost:5000

API Health Check: http://localhost:5000/api/health

🔧 API Endpoints
Authentication

POST /api/auth/register – Register user

POST /api/auth/login – Login user

GET /api/auth/me – Get current user

PUT /api/auth/profile – Update profile

Complaints

POST /api/complaints – Create complaint (AI analyzed)

GET /api/complaints/my-complaints – User complaints

GET /api/complaints/:id – Complaint details

POST /api/complaints/:id/messages – Add message

POST /api/complaints/:id/feedback – Submit feedback

Admin

GET /api/admin/complaints – All complaints

PUT /api/admin/complaints/:id/status – Update status

PUT /api/admin/complaints/:id/assign – Assign staff

GET /api/admin/analytics – Analytics data

GET /api/admin/ai-insights – AI insights

AI Services

POST /api/ai/analyze – Sentiment & category analysis

POST /api/ai/generate-response – AI reply generation

POST /api/ai/insights – Generate insights

Notifications

GET /api/notifications – Get notifications

PUT /api/notifications/:id/read – Mark as read

POST /api/notifications/send-email – Email notification

POST /api/notifications/send-sms – SMS notification

🎯 Usage Guide
👤 Users

Register/Login

Submit complaints using AI-powered form

Track complaint progress

Provide feedback after resolution

🧑‍💼 Staff

Access assigned complaints

Update status and resolution notes

Communicate with users and team

👨‍💼 Admin

Monitor analytics and AI insights

Manage staff accounts

Generate reports

Configure system settings

🔐 Security Features

JWT-based authentication

Password hashing using bcrypt

API rate limiting

CORS protection

Helmet.js security headers

Input validation & sanitization

🚀 Deployment
Production Build
npm run build

Production Checklist

Use strong JWT secrets

Configure production MongoDB URI

Set proper email/SMS credentials

Update CORS for production domain

🤝 Contributing

Fork the repository

Create a feature branch

Commit your changes

Push to the branch

Open a Pull Request
