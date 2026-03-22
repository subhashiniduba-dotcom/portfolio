# Subhashini Duba — Developer Portfolio

[![Portfolio](https://img.shields.io/badge/Portfolio-Live-6c5ce7?style=flat-square)](https://preview--dubasubhashini-portfolio.lovable.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat-square&logo=linkedin)](https://linkedin.com/in/subhashiniduba)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat-square&logo=github)](https://github.com/subhashiniduba)

> Full Stack Developer | React.js · Java · Android · SQL

---

## About Me

I am a passionate Full Stack Developer and final-year B.Tech Computer Science student at JNTU Hyderabad. I enjoy building user-friendly, real-world applications across web and mobile platforms — from responsive frontends in React to backend systems in Java and SQL.

---

## Projects

### 1. Women Safety App (Android)
**Tech Stack:** `Android Studio` `Kotlin` `Firebase` `Google Maps API`

A safety-focused Android application designed to protect women in emergency situations.

**Features:**
- **SOS Alert** — Hold button 3 seconds to send GPS location via SMS to emergency contacts
- **Live Location Sharing** — Real-time tracking streamed to trusted contacts via Firebase
- **Fake Call** — Simulate an incoming call to escape uncomfortable situations
- **Safe Route Navigation** — Google Maps with route deviation alerts
- **Volume Button Trigger** — Silently trigger SOS by pressing volume down 3×

**Architecture:** MVVM + Repository pattern, Foreground Services, Room DB

📁 [View Project Folder](./WomenSafetyApp)

---

### 2. Interactive Quiz Application
**Tech Stack:** `JavaScript` `HTML5` `CSS3`

A dynamic, fully client-side quiz platform with zero dependencies.

**Features:**
- 3 topics × 3 difficulty levels = 63 unique questions
- Countdown timer (25s / 20s / 15s per difficulty)
- Instant feedback with explanations for every answer
- Live score tracking, streak counter, best streak
- Full answer review at the end
- Keyboard support (press 1–4 or A–D to answer)

**Architecture:** Clean separation — `questions.js` (data) → `quiz.js` (engine) → `ui.js` (DOM) → `app.js` (controller)

📁 [View Project Folder](./InteractiveQuizApp)

---

### 3. E-Commerce Web Application
**Tech Stack:** `Java` `JSP` `MySQL` `Maven` `Tomcat`

A full-stack e-commerce platform with complete shopping flow.

**Features:**
- User registration & login with BCrypt password hashing
- Product catalogue with search and category filtering
- Shopping cart (add, update quantity, remove)
- Admin panel — product CRUD, user management, dashboard stats
- Role-based access control (Admin / User)
- Client-side validation on all forms

**Architecture:** MVC — Servlets (Controller) + JSP (View) + JDBC DAO (Model)

📁 [View Project Folder](./ECommerceApp)

---

### 4. Student Management System
**Tech Stack:** `Java` `JSP` `MySQL` `Maven` `Tomcat`

A multi-tier student management platform for academic institutions.

**Features:**
- Secure login for admin and students (BCrypt + sessions)
- Full CRUD for students, departments, and courses
- Optimized JOIN queries and aggregate stats dashboard
- Dynamic search by name, roll number, email, department, status
- Admin portal + student self-portal
- Role-based route protection via Servlet Filter

**Architecture:** 4-tier — Presentation (JSP) → Controller (Servlets) → Service (Business Logic) → DAO (JDBC)

📁 [View Project Folder](./StudentManagementSystem)

---

### 5. Portfolio AI Builder
**Tech Stack:** `HTML5` `CSS3` `JavaScript` `Claude AI API`

An AI-powered tool that converts a resume into a beautiful portfolio with a chatbot editor.

**Features:**
- Upload PDF, DOCX, TXT resumes
- AI parses resume and generates complete portfolio instantly
- Chat with AI to improve bio, descriptions, and structure
- Portfolio score (0–100%) with improvement tips
- One-click HTML portfolio export

📁 [View Project Folder](./PortfolioBuilder)

---

## Skills

### Frontend
`React.js` `JavaScript (ES6+)` `HTML5` `CSS3` `Tailwind CSS` `Responsive Design`

### Backend
`Java` `Servlet API` `JSP` `JSTL` `Node.js`

### Mobile
`Android Studio` `Kotlin` `Firebase` `Google Maps SDK`

### Database
`MySQL` `SQL` `JDBC` `Room DB`

### Tools & DevOps
`Git` `GitHub` `Maven` `Tomcat` `VS Code` `Figma` `Postman`

---

## Education

| Degree | Institution | Year | CGPA |
|--------|------------|------|------|
| B.Tech — Computer Science Engineering | JNTU Hyderabad | 2021–2025 | 8.4 |

---

## Certifications

- React.js Developer — Udemy (2023)
- Android Development — Google Developer Training (2024)
- JavaScript Algorithms — freeCodeCamp (2023)

---

## Contact

| Channel | Link |
|---------|------|
| Email   | subhashini@email.com |
| LinkedIn | [linkedin.com/in/subhashiniduba](https://linkedin.com/in/subhashiniduba) |
| GitHub  | [github.com/subhashiniduba](https://github.com/subhashiniduba) |
| Portfolio | [dubasubhashini-portfolio.lovable.app](https://preview--dubasubhashini-portfolio.lovable.app) |

---

## Repository Structure

```
portfolio/
├── README.md                    ← This file
├── WomenSafetyApp/              ← Android safety app (Kotlin)
├── InteractiveQuizApp/          ← Frontend quiz (Vanilla JS)
├── ECommerceApp/                ← Full stack e-commerce (Java + MySQL)
├── StudentManagementSystem/     ← Multi-tier SMS (Java + MySQL)
└── PortfolioBuilder/            ← AI portfolio builder (JS + Claude API)
```

---

*Built with passion in Hyderabad, India 🇮🇳*
