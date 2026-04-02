# 🚀 AI-Powered Job Preparation Platform

A production-ready full-stack application that helps users optimize resumes, analyze job descriptions, and prepare for interviews using AI-driven insights.

---

## 📌 Overview

This platform allows users to:
- Upload and analyze resumes
- Compare resumes with job descriptions
- Identify skill gaps
- Generate personalized interview questions
- Export ATS-optimized resumes as PDFs

Built using a scalable 4-layer architecture, ensuring clean and maintainable code.

---

## ✨ Features

### 🔐 Authentication & Security
- JWT-based authentication
- Token blacklisting for secure session management
- Protected routes for authorized users

### 🧠 AI-Powered Analysis
- Resume parsing using Gemini API
- Job description comparison
- Skill gap detection
- AI-generated technical and behavioral interview questions

### 📄 Resume & PDF Generation
- Dynamic resume enhancement
- ATS-friendly formatting
- PDF generation using Puppeteer

### 🌐 Frontend
- React.js with SCSS styling
- Responsive and clean UI
- Context API for state management
- Custom hooks for reusable logic

### ⚙️ Backend
- Node.js and Express.js
- RESTful APIs
- File uploads using Multer
- MongoDB Atlas integration

---

## 🏗️ Architecture

UI Layer (React + SCSS)  
↓  
Service Layer (API Calls)  
↓  
State Management (Context API)  
↓  
Backend API (Node.js + Express + MongoDB)

---

## 🛠️ Tech Stack

**Frontend**
- React.js
- SCSS
- Context API

**Backend**
- Node.js
- Express.js

**Database**
- MongoDB Atlas

**AI Integration**
- Gemini API

**Other Tools**
- Puppeteer
- Multer
- JWT

---

## ⚙️ Installation & Setup

### 1. Clone the repository
git clone [https://github.com/ayush-m1911/AI-Job-Preparation.git](https://github.com/ayush-m1911/AI-Job-Preparation.git)  
cd your-repo  

---

### 2. Setup Backend
cd backend  
npm install  

Create a `.env` file:
PORT=5000  
MONGO_URI=your_mongodb_uri  
JWT_SECRET=your_secret  
GEMINI_API_KEY=your_api_key  

Run backend:
npm run dev  

---

### 3. Setup Frontend
cd frontend  
npm install  
npm start  

---

## 📂 Project Structure

/frontend  
  /components  
  /pages  
  /context  
  /hooks  

/backend  
  /controllers  
  /routes  
  /middlewares  
  /models  
  /services  

---

## 🚀 Key Highlights

- End-to-end full-stack implementation  
- AI-powered resume and interview preparation  
- Secure authentication with token invalidation  
- Clean and scalable architecture  
- Production-ready design  

---

## 📌 Future Improvements

- Role-based access control  
- Resume scoring system  
- Real-time interview simulation  
- Multi-language support  
- Analytics dashboard  

---

## 🤝 Contribution

Contributions are welcome. Fork the repository and submit a pull request.

---

## 📜 License

This project is licensed under the MIT License.

---

## 💡 Note

If this project is inspired by an existing implementation, proper credit should be given and significant improvements are recommended.
