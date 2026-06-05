# 🎓 Placement Portal - MERN Stack

A modern, production-ready placement management system for BCA students with role-based access control, dark/light mode, and glassmorphism UI.

![MERN Stack](https://img.shields.io/badge/Stack-MERN-green)
![React](https://img.shields.io/badge/React-18.2.0-blue)
![Node](https://img.shields.io/badge/Node-16+-green)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-brightgreen)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 🌟 Live Demo

**Frontend:** Deploy on Vercel  
**Backend:** Deploy on Render  
**Database:** MongoDB Atlas

## 📸 Screenshots

### Landing Page
Modern hero section with animated cards and gradient backgrounds.

### Student Dashboard
Interactive dashboard with application analytics and profile completion tracker.

### Job Listings
Advanced search and filter options with glassmorphism cards.

### Dark Mode
Seamless dark/light mode toggle with smooth transitions.

## 🚀 Features

### 🧑‍🎓 Student Features
- Complete profile management with skills, education, projects
- Resume upload (PDF)
- Job search and filtering
- Bookmark jobs
- Track application status
- Profile completion percentage
- **21 Placement Preparation Tests** (NEW!)
  - Aptitude Tests (Quantitative, Logical, Verbal, Data Interpretation)
  - Technical Tests (C, Java, Python, DSA, Algorithms, DBMS, OS, Networks)
  - Coding Challenges (Easy, Medium, Hard problems)
  - Core Subjects (OOP, Software Engineering, Web Tech, Cloud)

### 🧑‍💼 Recruiter Features
- Post, edit, and delete job openings
- View all student profiles
- Filter students by skills
- Manage applications (accept/reject)
- Dashboard with analytics

### 🔐 Security
- JWT authentication
- bcrypt password hashing
- Protected routes
- Role-based access control
- Input validation

### 🎨 UI/UX
- Dark & Light mode
- Glassmorphism design
- Fully responsive
- Smooth animations
- Modern gradient UI

## 📁 Project Structure

```
placement-portal/
├── frontend/          # React.js frontend
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── utils/
│   │   └── styles/
│   └── package.json
│
├── backend/           # Node.js + Express backend
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── server.js
│
└── README.md
```

## 🛠 Tech Stack

- **Frontend**: React.js, Tailwind CSS, Framer Motion
- **Backend**: Node.js, Express.js
- **Database**: MongoDB Atlas
- **Authentication**: JWT + bcrypt
- **Deployment**: Vercel (Frontend) + Render (Backend)

## ⚡ Quick Start

### Automated Installation (Windows)
```bash
# 1. Install dependencies
install.bat

# 2. Seed database with sample jobs (8 jobs + recruiter account)
seed-database.bat

# 3. Start both servers
start-dev.bat
```

### What You Get:
- ✅ 8 Sample Jobs (Full Stack, Frontend, Backend, Intern, etc.)
- ✅ 21 Practice Tests (Aptitude, Technical, Coding, Core)
- ✅ Sample Recruiter Account (recruiter@example.com / recruiter123)
- ✅ Fully Functional Portal

### Manual Installation

#### Prerequisites
- Node.js (v16 or higher)
- MongoDB Atlas account (or local MongoDB)
- Git

#### Backend Setup
```bash
cd backend
npm install
copy .env.example .env
# Edit .env with your MongoDB URI and JWT secret
npm run dev
```

#### Frontend Setup
```bash
cd frontend
npm install
copy .env.example .env
# Edit .env with your backend URL
npm start
```

### 📚 Detailed Guides
- [Quick Start Guide](./QUICKSTART.md) - Get running in 5 minutes
- [Complete Setup Guide](./SETUP.md) - Detailed installation steps
- [Deployment Guide](./DEPLOYMENT.md) - Deploy to production
- [Features Documentation](./FEATURES.md) - Complete feature list
- [Project Summary](./PROJECT_SUMMARY.md) - For viva/presentation

## 🌐 Deployment

### Frontend (Vercel)
```bash
cd frontend
vercel --prod
```

### Backend (Render)
- Connect GitHub repository
- Set environment variables
- Deploy

### Database (MongoDB Atlas)
- Create cluster
- Whitelist IP addresses
- Get connection string

## 🔑 Environment Variables

### Backend (.env)
```
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
PORT=5000
NODE_ENV=production
```

### Frontend (.env)
```
REACT_APP_API_URL=your_backend_url
```

## 👨‍💻 Author

BCA Student Project - 2026

## 📄 License

MIT License
"# Placement-Portal_New" 
