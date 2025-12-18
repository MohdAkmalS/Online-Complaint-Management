Online Complaint Management System
A comprehensive complaint management system with modern web technologies.

🚀 Features
💬 User Features
Chat-Based Complaint Submission - Natural language complaint entry with AI extraction
Complaint Tracking Dashboard - Real-time status updates and resolution tracking
Feedback & Rating System - Post-resolution rating and feedback collection
Email/SMS Notifications - Automatic updates on status changes
🧑‍💼 Admin & Staff Features
Admin Dashboard - Central control panel for complaint management
Auto-Generated Reports - Weekly/monthly summaries with AI-generated insights
Team Collaboration Panel - Multi-staff complaint handling and communication
🛠 Tech Stack
Frontend
Vite - Fast build tool and dev server
React 18 - Modern React with hooks
Tailwind CSS - Utility-first CSS framework
React Router - Client-side routing
Axios - HTTP client
React Hook Form - Form handling
React Hot Toast - Notifications
Lucide React - Icon library
Recharts - Data visualization
Backend
Node.js - JavaScript runtime
Express.js - Web framework
MongoDB - NoSQL database
Mongoose - MongoDB ODM
JWT - Authentication
Bcrypt - Password hashing
Nodemailer - Email service
📦 Installation & Setup
Prerequisites
Node.js (v16 or higher)
MongoDB (local or cloud)
Email service credentials (Gmail)
1. Clone the Repository
git clone <repository-url>
cd complaint-management-system
2. Install Dependencies
# Install root dependencies
npm install

# Install all dependencies (root, server, client)
npm run install-all
3. Environment Configuration
Server Environment
Create server/.env file:

# Server Configuration
PORT=5000
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/complaint-management

# JWT Secret
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production

# Client URL
CLIENT_URL=http://localhost:5173

# Email Configuration (Gmail)
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password

### 4. Start the Application

#### Development Mode (Both Frontend & Backend)
```bash
npm run dev
Individual Services
# Backend only
npm run server

# Frontend only
npm run client
5. Access the Application
Frontend: http://localhost:5173
Backend API: http://localhost:5000
API Health Check: http://localhost:5000/api/health
🔧 API Endpoints
Authentication
POST /api/auth/register - User registration
POST /api/auth/login - User login
GET /api/auth/me - Get current user
PUT /api/auth/profile - Update profile
Complaints
POST /api/complaints - Create complaint (with AI analysis)
GET /api/complaints/my-complaints - Get user's complaints
GET /api/complaints/:id - Get complaint details
POST /api/complaints/:id/messages - Add message
POST /api/complaints/:id/feedback - Submit feedback
Admin
GET /api/admin/complaints - Get all complaints
PUT /api/admin/complaints/:id/status - Update status
PUT /api/admin/complaints/:id/assign - Assign to staff
GET /api/admin/analytics - Get analytics data
GET /api/admin/ai-insights - Get AI insights
AI Services
POST /api/ai/analyze - Analyze text (sentiment, category)
POST /api/ai/generate-response - Generate AI response
POST /api/ai/insights - Generate insights from complaints
Notifications
GET /api/notifications - Get user notifications
PUT /api/notifications/:id/read - Mark as read
POST /api/notifications/send-email - Send email notification
POST /api/notifications/send-sms - Send SMS notification
🎯 Usage Guide
For Users
Register/Login - Create account or sign in
Create Complaint - Use the AI-powered form to submit issues
Track Progress - Monitor complaint status and communicate with staff
Provide Feedback - Rate resolution quality after completion
For Staff
Access Admin Panel - View assigned complaints
Update Status - Change complaint status and add resolution notes
Collaborate - Communicate with team members and customers
For Admins
Monitor System - View analytics dashboard and AI insights
Manage Staff - Create staff accounts and assign complaints
Generate Reports - Export AI-generated insights and trends
System Configuration - Configure notification preferences
🔐 Security Features
JWT-based authentication
Password hashing with bcrypt
Rate limiting on API endpoints
CORS protection
Helmet.js security headers
Input validation and sanitization
🚀 Deployment
Production Build
npm run build
Environment Variables for Production
Ensure all environment variables are properly configured for production:

Use strong JWT secrets
Configure production MongoDB URI
Set up proper email/SMS credentials
Configure CORS for production domain
🤝 Contributing
Fork the repository
Create a feature branch
Commit your changes
Push to the branch
Create a Pull Request
📄 License
This project is licensed under the MIT License.
