# 📚 StudySphere – Campus & Remote Study Session Finder

> 🚧 **Project Status:** **In Progress**
>
> This project is currently under active development as part of a **Software Engineering Semester Project**. New features and documentation are being added continuously.

A web-based application that helps college and university students create, discover, and join study sessions. StudySphere supports both physical and virtual study sessions, making collaboration easier for students studying on campus or remotely.

---

## 📋 Table of Contents

- Overview
- Features
- Tech Stack
- Project Structure
- Database Setup
- Running the Application
- User Roles
- Modules
- Screenshots / Pages
- Development Status
- Future Enhancements
- License
- Authors

---

# Overview

StudySphere is a study session management system developed for students to organize and participate in collaborative study groups. The platform enables students to create study sessions, search sessions by course or topic, join available sessions, and report fake or inappropriate sessions.

The system provides secure user authentication, participant management, trusted meeting link validation, and an administrator dashboard for monitoring and maintaining the platform.

---

# Features

## 👨‍🎓 Student

- User Registration
- Secure Login & Logout
- Create Physical Study Sessions
- Create Virtual Study Sessions
- Search Sessions by Course Code
- Filter Sessions by Topic, Date, Mode, and Location
- Join Study Sessions
- Leave Study Sessions
- View Session Details
- Report Fake or Inappropriate Sessions
- Request Session Deletion

## 👨‍💼 Administrator

- Administrator Login
- View All Study Sessions
- Manage Registered Users
- Review Reported Sessions
- Remove Fake or Inappropriate Sessions
- Approve Session Deletion Requests
- Monitor Platform Activities

## ⚙️ System

- Role-Based Authentication
- Session Lock Before Start Time
- Trusted Meeting Link Validation
- Automatic Removal of Expired Sessions
- Automatic Hiding of Highly Reported Sessions
- Responsive User Interface

---

# Tech Stack

| Layer | Technology |
|--------|------------|
| Frontend | JSP, HTML5 |
| Styling | CSS3 |
| Client-side | JavaScript |
| Backend | Java (Jakarta Servlet) |
| Database | MySQL |
| Database Connectivity | JDBC |
| Server | Apache Tomcat 10+ |
| Build Tool | Apache Ant |
| IDE | NetBeans IDE |
| Version Control | Git & GitHub |

---

# Project Structure

```text
StudySphere/
│
├── src/java/com/studysphere/
│   ├── DBConnection.java
│   ├── LoginServlet.java
│   ├── RegisterServlet.java
│   ├── LogoutServlet.java
│   ├── CreateSessionServlet.java
│   ├── ViewSessionServlet.java
│   ├── SearchSessionServlet.java
│   ├── JoinSessionServlet.java
│   ├── LeaveSessionServlet.java
│   ├── ReportSessionServlet.java
│   ├── AdminDashboardServlet.java
│   └── ManageUsersServlet.java
│
├── web/
│   ├── index.html
│   ├── Login.jsp
│   ├── Register.jsp
│   ├── StudentDashboard.jsp
│   ├── CreateSession.jsp
│   ├── ViewSessions.jsp
│   ├── SessionDetails.jsp
│   ├── AdminDashboard.jsp
│   ├── css/
│   ├── js/
│   └── images/
│
├── database/
│   └── StudySphere.sql
│
├── build/
├── dist/
├── nbproject/
├── build.xml
└── README.md
```

---

# Database Setup

### Create Database

```sql
CREATE DATABASE StudySphere;
USE StudySphere;
```

### Create Tables

- Users
- Study_Sessions
- Participants
- Reports
- Delete_Requests

Import the SQL file provided inside the project.

---

# Running the Application

## Requirements

- Java JDK 17+
- Apache Tomcat 10+
- MySQL 8+
- NetBeans IDE
- MySQL Connector/J

## Steps

1. Clone the repository.

```bash
git clone https://github.com/your-username/StudySphere.git
```

2. Import the project into NetBeans.

3. Create the MySQL database.

4. Import the SQL file.

5. Configure the database connection in `DBConnection.java`.

6. Build and deploy the project on Apache Tomcat.

7. Open:

```
http://localhost:8080/StudySphere/Login.jsp
```

---

# User Roles

## Student

- Register
- Login
- Create Study Sessions
- Search & Filter Sessions
- Join Sessions
- Leave Sessions
- Report Sessions

## Administrator

- Login
- Manage Users
- Manage Study Sessions
- Review Reports
- Delete Fake Sessions

---

# Modules

- User Authentication
- Student Dashboard
- Study Session Management
- Search & Filter
- Join / Leave Session
- Report Management
- Admin Dashboard

---

# Screenshots / Pages

| Page | Access |
|------|--------|
| Home | Public |
| Login | Public |
| Registration | Public |
| Student Dashboard | Student |
| Create Session | Student |
| View Sessions | Student |
| Session Details | Student |
| Admin Dashboard | Administrator |

---

# 🚧 Development Status

### ✅ Completed

- Project Planning
- Software Requirements Specification (SRS)
- UML Diagrams
- Database Design
- GitHub Repository Setup

### 🚀 Currently Working On

- User Authentication
- Student Dashboard
- Session Management
- Admin Module

### 📅 Planned

- Testing
- Deployment
- Final Documentation

---

# Future Enhancements

- Email Notifications
- Mobile Application
- Chat Between Participants
- Calendar Integration
- AI Study Recommendations

---

# License

This project is developed for educational purposes as part of a **Software Engineering Semester Project**.

---

# Authors

**StudySphere – Campus & Remote Study Session Finder**

Developed using **Java (Jakarta Servlet & JSP), HTML, CSS, JavaScript, JDBC, MySQL, Apache Tomcat, Git, and GitHub**.
