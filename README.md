# 📚 StudySphere – Campus & Remote Study Session Finder

A full-stack web application that helps college and university students create, discover, and join study sessions. Built using **Java Spring Boot**, **Spring Security**, **MySQL**, and **Bootstrap**, StudySphere provides a secure platform for both physical and virtual collaborative learning.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database Setup](#database-setup)
- [Running the Application](#running-the-application)
- [User Roles](#user-roles)
- [API Endpoints](#api-endpoints)
- [Screenshots / Pages](#screenshots--pages)
- [Known Limitations](#known-limitations)
- [Future Enhancements](#future-enhancements)

---

# Overview

**StudySphere** is a centralized web platform designed to simplify academic collaboration among students. Instead of using multiple messaging applications, students can easily organize and participate in study sessions from one secure platform.

The application supports both **Physical** and **Virtual** study sessions while providing secure authentication, participant management, meeting link validation, and administrator moderation.

---

# Features

### 👨‍🎓 Student Features

- ✅ Secure User Registration & Login
- ✅ Create Physical Study Sessions
- ✅ Create Virtual Study Sessions
- ✅ Search Sessions by Course Code
- ✅ Search Sessions by Topic
- ✅ Filter Sessions by Date, Mode, and Location
- ✅ Join and Leave Study Sessions
- ✅ View Session Details
- ✅ Report Fake or Inappropriate Sessions
- ✅ Request Session Deletion

### 👨‍💼 Administrator Features

- ✅ Secure Administrator Login
- ✅ Manage Users
- ✅ Review Reported Sessions
- ✅ Remove Fake or Inappropriate Sessions
- ✅ Approve Session Deletion Requests
- ✅ Monitor Platform Activities

### ⚙️ System Features

- ✅ Trusted Meeting Link Validation
- ✅ BCrypt Password Encryption
- ✅ Role-Based Authentication
- ✅ Session Locking Before Start Time
- ✅ Automatic Removal of Expired Sessions
- ✅ Automatic Hiding of Highly Reported Sessions
- ✅ Responsive User Interface

---

# Tech Stack

| Layer | Technology |
|--------|------------|
| Frontend | HTML5, CSS3, JavaScript, Bootstrap |
| Backend | Java Spring Boot |
| Security | Spring Security + BCrypt |
| ORM | Spring Data JPA (Hibernate) |
| Database | MySQL 8 |
| Build Tool | Maven |
| Server | Apache Tomcat (Embedded Spring Boot) |
| IDE | IntelliJ IDEA / Eclipse / VS Code |

---

# Project Structure

```
StudySphere/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/studysphere/
│       │       ├── controller/
│       │       ├── service/
│       │       ├── repository/
│       │       ├── model/
│       │       ├── dto/
│       │       ├── security/
│       │       ├── config/
│       │       └── StudySphereApplication.java
│       │
│       ├── resources/
│       │   ├── static/
│       │   │   ├── css/
│       │   │   ├── js/
│       │   │   └── images/
│       │   │
│       │   ├── templates/
│       │   ├── application.properties
│       │   └── data.sql
│
├── pom.xml
├── README.md
└── docs/
    ├── SRS.pdf
    ├── ER_Diagram.png
    ├── UseCaseDiagram.png
    └── ProjectReport.pdf
```

---

# Database Setup

## 1. Create Database

```sql
CREATE DATABASE studysphere;
USE studysphere;
```

---

## 2. Create Required Tables

```sql
Users
Study_Sessions
Participants
Reports
Delete_Requests
Notifications
```

(Actual SQL scripts are available inside the `/database` folder.)

---

## 3. Configure Database

Update `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studysphere
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

# Running the Application

## Prerequisites

- Java JDK 17+
- Maven 3.8+
- MySQL 8+
- IntelliJ IDEA / Eclipse / VS Code

---

## Steps

### Clone Repository

```bash
git clone https://github.com/your-username/StudySphere.git
```

### Navigate to Project

```bash
cd StudySphere
```

### Configure Database

- Start MySQL
- Create the `studysphere` database
- Update `application.properties`

### Run the Project

```bash
mvn spring-boot:run
```

or

```bash
./mvnw spring-boot:run
```

Application URL

```
http://localhost:8080
```

---

# User Roles

| Role | Capabilities |
|------|--------------|
| Student | Register, Login, Create Sessions, Join Sessions, Search Sessions, Leave Sessions, Report Sessions |
| Administrator | Login, Manage Users, Review Reports, Delete Sessions, Approve Deletion Requests, Monitor Platform |

---

# API Endpoints

## Authentication

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/register` | POST | Register new user |
| `/login` | POST | User login |
| `/logout` | POST | Logout |

---

## Study Sessions

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/sessions` | GET | View all sessions |
| `/sessions/create` | POST | Create study session |
| `/sessions/update/{id}` | PUT | Update session |
| `/sessions/delete/{id}` | DELETE | Delete session |
| `/sessions/search` | GET | Search sessions |
| `/sessions/filter` | GET | Filter sessions |

---

## Participation

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/join/{id}` | POST | Join session |
| `/leave/{id}` | POST | Leave session |

---

## Reports

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/report/{id}` | POST | Report session |
| `/admin/reports` | GET | View reports |

---

## Admin

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/admin/dashboard` | GET | Dashboard |
| `/admin/users` | GET | Manage users |
| `/admin/sessions` | GET | Manage sessions |
| `/admin/delete-request` | POST | Approve deletion |

---

# Screenshots / Pages

| Page | Access |
|------|--------|
| Home Page | Public |
| Login Page | Public |
| Registration Page | Public |
| Student Dashboard | Student |
| Create Session | Student |
| Search Sessions | Student |
| Session Details | Student |
| My Sessions | Student |
| Admin Dashboard | Administrator |
| Manage Users | Administrator |
| Manage Reports | Administrator |

---

# Known Limitations

- Email notifications are not implemented.
- Calendar integration is unavailable.
- Mobile application is not available.
- Offline mode is not supported.
- Maximum of 20 participants per study session.

---

# Future Enhancements

- 📧 Email Notifications
- 📱 Android & iOS Mobile App
- 📅 Google Calendar Integration
- 🤖 AI-Based Study Partner Recommendation
- 💬 Real-Time Chat
- 📹 Built-in Video Meeting
- 📊 Analytics Dashboard
- 🔔 Push Notifications

---

# License

This project is developed for **educational purposes** as part of a **Software Engineering academic project**.

---

# Authors

**StudySphere – Campus & Remote Study Session Finder**

Developed using **Java Spring Boot**, **Spring Security**, **MySQL**, and **Bootstrap** as a Software Engineering Semester Project.

---

⭐ If you found this project useful, consider giving it a star on GitHub!
