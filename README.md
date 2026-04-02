🚀 AI-Powered Job Preparation Platform

A production-ready full-stack application that helps users optimize their resumes, analyze job descriptions, and prepare for interviews using AI-driven insights.

📌 Overview

This application enables users to:

Upload and analyze resumes
Compare resumes with job descriptions
Identify skill gaps
Generate personalized interview questions
Export ATS-optimized resumes as PDFs

Built with a scalable 4-layer architecture, the platform integrates modern web technologies with AI capabilities to deliver a seamless user experience.

✨ Features
🔐 Authentication & Security
JWT-based authentication system
Token blacklisting for secure session management
Protected routes for authorized access
🧠 AI-Powered Analysis
Resume parsing using Gemini API
Job description comparison
Skill gap detection
AI-generated:
Technical interview questions
Behavioral interview questions
📄 Resume & PDF Generation
Dynamic resume enhancement
ATS-optimized formatting
PDF generation using Puppeteer
🌐 Frontend
Built with React.js
Styled using SCSS
Responsive and clean UI
Context API for state management
Custom hooks for reusable logic
⚙️ Backend
Node.js + Express.js
RESTful API architecture
File uploads handled via Multer
MongoDB Atlas for persistent storage
🏗️ Architecture

The project follows a 4-layer architecture:

UI Layer (React + SCSS)
↓
Service Layer (API calls)
↓
State Management (Context API)
↓
Backend API (Node.js + Express + MongoDB)

This ensures:

Scalability
Maintainability
Clean separation of concerns
🛠️ Tech Stack
Frontend
React.js
SCSS
Context API
Backend
Node.js
Express.js
Database
MongoDB Atlas
AI Integration
Gemini API
Other Tools
Puppeteer (PDF generation)
Multer (file handling)
JWT (authentication)
⚙️ Installation & Setup
1. Clone the repository
git clone https://github.com/your-username/your-repo.git
cd your-repo
2. Setup Backend
cd backend
npm install

Create a .env file:

PORT=5000
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret
GEMINI_API_KEY=your_api_key

Run backend:

npm run dev
3. Setup Frontend
cd frontend
npm install
npm start
📂 Project Structure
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
🚀 Key Highlights
End-to-end full-stack implementation
AI-driven resume and interview preparation
Secure authentication with token invalidation
Clean and scalable architecture
Real-world project suitable for production
📌 Future Improvements
Role-based access control
Resume scoring system
Real-time interview simulation
Multi-language support
Advanced analytics dashboard
🤝 Contribution

Contributions are welcome!
Feel free to fork the repo and submit a pull request.

📜 License

This project is licensed under the MIT License.

💡 Inspiration

Built to simplify and enhance the job preparation process using AI and modern web technologies.
