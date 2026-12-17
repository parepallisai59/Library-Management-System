# 📚 Library Management System

A web-based Library Management System built using **Java, Spring Boot, Spring Security, Spring Data JPA, and MySQL**. It simplifies library operations by providing a centralized platform for managing books, users, and book issue records.

The application provides separate Admin and User experiences with role-based access control, helping organize library activities through a web interface.

## 🌐 Live Application

**Live Demo:** https://library-management-1-ty4o.onrender.com

**GitHub Repository:** https://github.com/parepallisai59/Library-Management-System

> The application is hosted on Render's free plan. The first request after inactivity may take some time because the service can spin down.

---

## 🎯 Problem Statement

Managing a library manually or through disconnected records can create several operational difficulties:

- Maintaining book information and records manually is time-consuming.
- Tracking book issues and returns becomes difficult as the number of users increases.
- Managing user information separately from book records can lead to inconsistencies.
- Administrators need a centralized way to manage library operations.
- Users need a convenient way to access library services without depending entirely on manual assistance.

## 💡 Proposed Solution

The Library Management System provides a centralized web application that digitizes important library operations.

It allows administrators to manage books and library users, while registered users can access their accounts and interact with the library system.

By combining a Java-based backend with a relational database, the application maintains structured records and makes library operations easier to manage.

## ✨ Key Features

### 👨‍💼 1. Admin Dashboard

The Admin module provides administrative access to library operations.

- Admin authentication and login.
- Manage book records.
- Add new books.
- View existing books.
- Update book information.
- Delete book records.
- Manage library-related issue records.
- Access administrative functionality through a dedicated dashboard.

### 👤 2. User Dashboard

The User module provides registered users with access to the application.

- User registration.
- Secure login.
- Personalized user dashboard.
- Access library-related information.
- Interact with the library system using a user account.

### 📖 3. Book Management

The application supports CRUD operations for managing book information.

- **Create:** Add new book records.
- **Read:** Retrieve and view book information.
- **Update:** Modify existing book details.
- **Delete:** Remove book records.

### 🔄 4. Book Issue Management

The application includes a dedicated issue-management module.

- Maintain book issue records.
- Associate issue records with users and books.
- Process book issue-related operations.
- Maintain records of book transactions.

### 🔐 5. Authentication and Security

- Separate Admin and User roles.
- Spring Security integration.
- Role-based authorization.
- Protected administrative and user routes.
- Password encoding using BCrypt.
- User registration and login functionality.
- Password reset functionality.

### ⚠️ 6. Exception Handling

- Centralized exception handling.
- Structured error responses.
- Improved handling of application errors.

---

## ⚙️ How the Application Works

The application follows a layered architecture, separating the web interface, request handling, business logic, and database operations.

### Application Workflow

1. **Access the application:** Users open the Library Management System through a web browser.
2. **Authentication:** Users register or log in using their credentials.
3. **Role verification:** Spring Security checks the user's role and controls access to protected functionality.
4. **Dashboard access:** Admins and regular users access their respective dashboards.
5. **Request processing:** The controller receives the request and communicates with the service layer.
6. **Business logic:** The service layer processes the requested operation.
7. **Database interaction:** Spring Data JPA communicates with MySQL through repository interfaces.
8. **Response:** The application returns the processed result to the user interface.

### Architecture

```text
             USER / ADMIN
                   |
                   v
             WEB BROWSER
                   |
                   v
          HTML / CSS / JavaScript
                   |
                   v
          SPRING BOOT APPLICATION
                   |
                   v
          SPRING SECURITY
          (Authentication &
           Authorization)
                   |
                   v
             CONTROLLER
                   |
                   v
             SERVICE LAYER
             (Business Logic)
                   |
                   v
           REPOSITORY LAYER
            (Spring Data JPA)
                   |
                   v
              MYSQL DATABASE
```

### Backend Architecture

The backend is organized into separate layers to improve code readability, maintainability, and separation of responsibilities.

| Layer | Responsibility |
|---|---|
| Controller | Handles HTTP requests and responses. |
| Service | Contains application business logic. |
| Repository | Performs database operations. |
| Model | Defines database entities. |
| DTO | Transfers structured data between application components. |
| Config | Configures application security and related settings. |
| Exception | Handles application errors centrally. |

---

## 🛠️ Technologies Used

### Backend Technologies

| Technology | Purpose |
|---|---|
| Java 17 | Core programming language and application logic. |
| Spring Boot 4.1.1 | Backend application development. |
| Spring MVC | Handles web requests and controllers. |
| Spring Security | Authentication and role-based authorization. |
| Spring Data JPA | Simplifies database operations. |
| Hibernate | ORM implementation for database interaction. |
| Maven | Dependency management and project build automation. |

### Frontend Technologies

| Technology | Purpose |
|---|---|
| HTML5 | Structures web pages. |
| CSS3 | Provides styling and responsive layouts. |
| JavaScript | Handles client-side interactions. |
| Thymeleaf | Server-side template rendering. |

### Database and Deployment

| Technology | Purpose |
|---|---|
| MySQL | Stores users, books, and issue records. |
| MySQL Connector/J | Connects the application to MySQL. |
| Docker | Packages the application into a container. |
| Render | Hosts and deploys the application. |
| Git | Tracks source-code changes. |
| GitHub | Stores and manages the project repository. |

---

## 🗂️ Project Structure

```text
library-management/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/library/management/
│   │   │       │
│   │   │       ├── config/
│   │   │       │   └── SecurityConfig.java
│   │   │       │
│   │   │       ├── controller/
│   │   │       │   ├── AdminController.java
│   │   │       │   ├── AdminPageController.java
│   │   │       │   ├── BookController.java
│   │   │       │   ├── HomeController.java
│   │   │       │   ├── IssueController.java
│   │   │       │   ├── PasswordResetController.java
│   │   │       │   ├── UserController.java
│   │   │       │   └── UserPageController.java
│   │   │       │
│   │   │       ├── dto/
│   │   │       ├── exception/
│   │   │       ├── model/
│   │   │       ├── repository/
│   │   │       ├── service/
│   │   │       │
│   │   │       └── LibraryManagementApplication.java
│   │   │
│   │   └── resources/
│   │       ├── static/
│   │       │   └── css/
│   │       │       └── style.css
│   │       │
│   │       ├── templates/
│   │       │   ├── admin.html
│   │       │   ├── index.html
│   │       │   ├── login.html
│   │       │   ├── register.html
│   │       │   ├── reset-password.html
│   │       │   └── user.html
│   │       │
│   │       └── application.properties
│   │
│   └── test/
│
├── .mvn/
├── Dockerfile
├── pom.xml
├── mvnw
└── mvnw.cmd
```

---

## 🚀 Installation and Setup

### Prerequisites

Install the following before running the project:

- JDK 17 or later.
- MySQL Server.
- Visual Studio Code or another Java IDE.
- Git.

### Step 1: Clone the Repository

```bash
git clone https://github.com/parepallisai59/Library-Management-System.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Library-Management-System/library-management
```

### Step 3: Create the MySQL Database

Open MySQL and execute:

```sql
CREATE DATABASE library_management;
```

### Step 4: Configure Database Connection

Open:

`src/main/resources/application.properties`

Configure your MySQL connection:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/library_management
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

Replace the username and password with your own database credentials.

**Security:** Do not commit real database passwords or secret credentials to GitHub.

### Step 5: Run the Application

For Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

Alternatively:

```bash
mvn spring-boot:run
```

### Step 6: Open in Browser

```text
http://localhost:8080
```

---

## 🐳 Deployment

The application is containerized using Docker and deployed on Render.

**Deployment workflow:**

```text
Developer
   |
   v
Git Repository
   |
   v
GitHub
   |
   v
Render
   |
   v
Docker Build
   |
   v
Deployed Spring Boot Application
   |
   v
Live Web Application
```

---

## 🎓 Learning Outcomes

Developing this project provided practical experience in:

- Building backend applications using Java and Spring Boot.
- Understanding layered application architecture.
- Implementing CRUD operations using Spring Data JPA.
- Connecting Java applications with MySQL.
- Developing REST-based backend functionality.
- Implementing authentication and role-based authorization.
- Working with DTOs, repositories, and service classes.
- Handling application exceptions.
- Managing project dependencies using Maven.
- Using Git and GitHub for version control.
- Containerizing and deploying an application using Docker and Render.

---

## 🔮 Future Enhancements

Potential improvements for future versions include:

- Advanced book search and filtering.
- Book availability tracking.
- Automated overdue notifications.
- Fine calculation for late returns.
- Book reservation functionality.
- Reports and analytics for administrators.

---

## 👨‍💻 Author

**Satya Sai Karthikeya Ganesh Parepalli**

- GitHub: https://github.com/parepallisai59
- LinkedIn: https://linkedin.com/in/satya-sai-karthikeya-ganesh

---

⭐ If you find this project useful, consider giving the repository a star!
