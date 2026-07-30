# 📚 StudySphere – Campus & Remote Study Session Finder

StudySphere is a web-based platform that enables college and university students to create, discover, and join study sessions. The application supports both physical and virtual study sessions, making academic collaboration simple, secure, and accessible from anywhere.

The platform provides secure authentication, session management, trusted meeting link validation, participant management, and an administrator dashboard to maintain a safe learning environment.

---

## 🚀 Features

### 👨‍🎓 Student Features

- User Registration and Login
- Secure Authentication
- Create Study Sessions
- Physical & Virtual Study Sessions
- Search Sessions by Course Code or Topic
- Filter Sessions by Date, Mode, and Location
- Join and Leave Study Sessions
- View Participant Count
- Report Fake or Inappropriate Sessions
- Request Session Deletion

### 👨‍💼 Administrator Features

- Secure Admin Login
- Manage Users
- Review Reported Sessions
- Approve Session Deletion Requests
- Remove Fake or Inappropriate Sessions
- Monitor Platform Activities

### ⚙️ System Features

- Trusted Meeting Link Validation
- Automatic Session Lock (10 Minutes Before Start)
- Automatic Removal of Expired Sessions
- Automatic Hiding of Highly Reported Sessions
- BCrypt Password Encryption
- Responsive User Interface

---

# 🛠️ Technology Stack

## Frontend

- HTML5
- CSS3
- JavaScript
- Bootstrap

## Backend

- Java Spring Boot
- Spring Security
- Spring Data JPA (Hibernate)

## Database

- MySQL

## Build Tool

- Maven

---

# 🏗️ System Architecture

```
Browser (HTML/CSS/JavaScript)
            │
            ▼
Spring Boot REST Controller
            │
            ▼
Business Service Layer
            │
            ▼
Spring Data JPA (Hibernate)
            │
            ▼
MySQL Database
```

---

# 📂 Project Structure

```
StudySphere/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   ├── controller/
│   │   │   ├── service/
│   │   │   ├── repository/
│   │   │   ├── model/
│   │   │   ├── security/
│   │   │   └── StudySphereApplication.java
│   │   │
│   │   ├── resources/
│   │   │   ├── static/
│   │   │   ├── templates/
│   │   │   └── application.properties
│
├── pom.xml
└── README.md
```

---

# 👥 User Roles

## Student

- Register Account
- Login
- Create Study Session
- Search Sessions
- Join Session
- Leave Session
- Report Session
- Request Session Deletion

## Administrator

- Login
- Manage Users
- Review Reports
- Remove Fake Sessions
- Approve Deletion Requests
- Monitor System

---

# 📌 Functional Requirements

- User Registration
- User Authentication
- Create Study Session
- Edit Study Session
- Join Session
- Leave Session
- Search Sessions
- Filter Sessions
- Meeting Link Validation
- Reporting System
- Admin Dashboard
- Session Management

---

# 🔒 Security Features

- Spring Security Authentication
- BCrypt Password Hashing
- Role-Based Authorization
- Input Validation
- Secure Session Management
- Trusted Meeting Link Validation

---

# 📊 Database Tables

- Users
- Study_Sessions
- Participants
- Reports
- Delete_Requests
- Notifications

---

# 📅 Future Enhancements

- Email Notifications
- Push Notifications
- Calendar Integration
- AI-Based Study Partner Suggestions
- Mobile Application
- Attendance Tracking
- Analytics Dashboard

---

# 📖 Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/StudySphere.git
```

### Navigate to Project

```bash
cd StudySphere
```

### Configure Database

- Install MySQL
- Create a database named **studysphere**
- Update the database credentials in `application.properties`

### Run the Project

```bash
mvn spring-boot:run
```

Open your browser:

```
http://localhost:8080
```

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push your branch
5. Open a Pull Request

---

# 📄 License

This project is developed for educational purposes as part of a Software Engineering academic project.

---

# 👨‍💻 Authors

**Project:** StudySphere – Campus & Remote Study Session Finder

Developed as a Software Engineering Project using Java Spring Boot, MySQL, and Bootstrap.
