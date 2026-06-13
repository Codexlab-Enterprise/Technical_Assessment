# Course Enrollment System - Technical Assessment

## Overview

This repository contains a backend development assessment task for building a **Course Enrollment System**.

The objective of this task is to evaluate a candidate’s backend API development skills, database design, authentication handling, role-based access control, and ability to write clean, maintainable code.hCodexlab-Enterprise/Technical_Assessment

---

## Task Document

Please read the complete task instructions from the attached PDF:

**Course Enrollment System - Backend Assessment**

The PDF contains:

- Problem statement
- User roles and permissions
- Functional requirements
- Required APIs
- Database schema expectations
- Validation rules
- Expected output
- Submission instructions
- Evaluation criteria

---

## System Roles

The system should support the following user roles:

### Admin

Admin can:

- Create, update, delete, and list teachers
- Create, update, delete, and list students
- Create, update, delete, and list courses
- Assign teachers to courses
- View all enrollments

### Teacher

Teacher can:

- View assigned courses
- Update basic details/content of assigned courses
- View students enrolled in their own courses

### Student

Student can:

- Register and login
- View published/active courses
- Enroll in courses
- View their enrolled courses

---

## Core Requirements

The backend should include:

- JWT-based authentication
- Password hashing
- Role-based access control
- Course management
- Student enrollment flow
- Proper validation and error handling
- Clean database schema
- RESTful API structure
- README with setup instructions
- Postman collection or API documentation

---

## Suggested Tech Stack

Candidates may use any one of the following backend stacks:

### Node.js

- Express.js or NestJS
- MongoDB / PostgreSQL / MySQL
- JWT authentication

### Python

- FastAPI or Django REST Framework
- MongoDB / PostgreSQL / MySQL
- JWT authentication

---

## Expected Submission

The candidate should submit:

- GitHub repository link or ZIP file
- Complete source code
- `.env.example` file
- Database schema or migrations
- Postman collection or API documentation
- Setup and run instructions
- Seed/default admin credentials, if applicable

---

## Recommended Project Structure

Example structure:

```bash
course-enrollment-system/
│
├── src/
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── validators/
│   └── app.js
│
├── .env.example
├── package.json / requirements.txt
├── README.md
└── postman_collection.json
```

---

## Required Environment Variables

Example `.env.example`:

```env
PORT=5000
DATABASE_URL=your_database_connection_string
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=1d
```

---

## Evaluation Criteria

The submission will be evaluated based on:

- Working APIs
- Correct role-based access control
- Proper authentication flow
- Clean and scalable database schema
- Code structure and readability
- Validation and error handling
- API response consistency
- Completion within the given scope
- Quality of README and API documentation

---

## Important Notes

- Do not store plain text passwords.
- Protected APIs must require JWT token.
- Students should not be able to enroll twice in the same course.
- Teachers should only access their own assigned courses.
- Admin should have full access to users, courses, and enrollments.
- Focus on clean working APIs rather than UI or over-engineering.

---

## Submission Format

Please submit the completed task with the following details:

```text
Candidate Name:
Email:
GitHub Repository Link:
Tech Stack Used:
Database Used:
Setup Instructions:
Default Admin Credentials:
Postman Collection:
```

---

## License

This assessment task is intended for hiring and evaluation purposes only.
