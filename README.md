# Student Course Management and Learning Progress Tracking System

A full-stack web application that lets students register, enroll in courses, view course details, and track their learning progress, while giving administrators tools to manage courses, students, enrollments, and reports.

> **Status:** Week 1 – Project setup and documentation

---

## 1. Problem Statement

In many educational institutions, students struggle to:

- Find available courses
- Register for courses efficiently
- Monitor their learning progress
- Access course information in one place
- Track completed and pending modules

Administrators also find it hard to manage course enrollments and monitor student performance.

This project solves these problems with a centralized, secure, web-based platform for course enrollment, learning management, and progress tracking.

## 2. Objectives

1. Provide secure student registration and login
2. Allow students to view and enroll in courses
3. Enable administrators to create and manage courses
4. Track student learning progress
5. Generate progress reports
6. Provide real-time notifications and updates
7. Maintain secure access to academic data

## 3. User Roles

| Role | Capabilities |
|------|--------------|
| **Student** | Register/login, view profile, browse and search courses, enroll, access course content, mark modules complete, view progress, receive notifications |
| **Administrator** | Secure login, add/edit/delete courses, manage students, monitor enrollments, update course content, generate reports, view analytics dashboard |

## 4. Features

### Module 1: User Authentication
- Student registration and login
- Password encryption (hashing)
- Forgot password
- JWT-based authentication

### Module 2: Course Management
- Add, update, delete, and view courses
- Course fields: ID, name, instructor, duration (weeks), description, category

### Module 3: Course Enrollment
- Browse and search courses
- Enroll in a course
- View enrolled courses
- Flow: `Login → Browse Courses → Select Course → Enroll → Confirmation`

### Module 4: Learning Management
- View course modules (e.g., HTML, CSS, JavaScript, React, Node.js, MongoDB)
- Access learning materials
- Mark modules as completed and continue learning

### Module 5: Progress Tracking
- Completion percentage and progress bar
- Completed vs. pending modules

### Module 6: Dashboards
- **Student:** courses enrolled, completed, ongoing, progress statistics
- **Admin:** total students, total courses, active enrollments, completion reports

### Module 7: Notifications
- New course alerts, enrollment confirmations, assignment reminders, completion certificates
- Real-time delivery via WebSockets (Socket.IO)

## 5. Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | HTML5, CSS3, JavaScript, React, React Router, Context API / Redux |
| Backend | Node.js, Express.js |
| Database | MongoDB (Mongoose) |
| Authentication | JWT, bcrypt |
| Real-time | WebSockets, Socket.IO |
| Security | CORS, input validation, password hashing, error handling |
| Version Control | Git, GitHub |
| Deployment | Vercel / Netlify (frontend), Render (backend) |

## 6. Database Design (Planned)

**Students:** `student_id`, `name`, `email`, `password`, `department`

**Courses:** `course_id`, `course_name`, `instructor`, `duration`, `description`, `category`

**Enrollments:** `enrollment_id`, `student_id`, `course_id`, `enrollment_date`

**Progress:** `progress_id`, `student_id`, `course_id`, `completed_modules`, `progress_percentage`

## 7. Project Structure

```
student-course-tracker/
├── frontend/     # HTML/CSS/JS, later React app
├── backend/      # Node.js + Express API
├── docs/         # Documentation, diagrams, screenshots
├── .gitignore
└── README.md
```

## 8. Development Roadmap

| Week | Task |
|------|------|
| 1 | Create GitHub repository and project documentation |
| 2 | Design HTML pages (Home, Login, Register, Dashboard) |
| 3 | Style with CSS and make responsive |
| 4 | Client-side form validation and dynamic navigation |
| 5 | Reusable JavaScript modules and state management |
| 6 | Convert pages to components and implement routing |
| 7 | Connect to mock APIs; state with Context API/Redux |
| 8 | Create backend server and architecture |
| 9 | APIs for registration, login, course management |
| 10 | JWT authentication and protected routes |
| 11 | Design database schema |
| 12 | Integrate database and perform CRUD operations |
| 13 | Notifications/chat using WebSockets |
| 14 | Optimization: CORS, validation, hashing, error handling |
| 15 | Deploy (Vercel/Render/Netlify) and test |

## 9. Getting Started

```bash
git clone https://github.com/spidernishanta/student-course-tracker.git
cd student-course-tracker
```

Setup instructions for the frontend and backend will be added as development progresses.

## 10. Author

- **Name:** Nishanta
- **Campus:** AMET
- **Mentor:** Nishanta
