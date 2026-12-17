# Library Management System

## Project Overview

The Library Management System is a web-based application developed using Java and Spring Boot to simplify and organize library operations. It provides a centralized platform for managing books, users, and book issue records.

The application has two main user roles: Admin and User. Administrators can manage library records, while registered users can access the system through their accounts. The application uses MySQL to store information and Spring Data JPA to perform database operations.

**Live Application:** https://library-management-1-ty4o.onrender.com

**GitHub Repository:** https://github.com/parepallisai59/Library-Management-System

## Problem Statement

Managing library operations manually can become difficult as the number of books and users increases. Maintaining book records, tracking issued books, managing user information, and handling administrative activities require time and proper organization.

Manual record-keeping can also lead to duplicate entries, outdated information, and difficulties in tracking library transactions.

This project addresses these challenges by providing a centralized digital system that helps organize book information, user accounts, and issue records.

## Proposed Solution

The Library Management System provides a web-based platform where administrators and users can access different functionalities based on their roles.

It reduces the need for maintaining separate manual records by storing library information in a MySQL database. The backend processes user requests, performs the required operations, and returns the results through the web interface.

The application follows a layered architecture to separate request handling, business logic, and database operations.

## Features

### 1. Admin Management

The Admin module provides access to administrative operations.

- Admin login and authentication.
- Dedicated Admin dashboard.
- Add new books to the library.
- View available book records.
- Update existing book information.
- Delete book records.
- Manage library-related issue records.

### 2. User Management

The User module allows individuals to access the application through their accounts.

- New user registration.
- User login and authentication.
- Dedicated User dashboard.
- Access to library-related information.
- User account management.

### 3. Book Management

The application supports CRUD operations for maintaining book records.

- Create new book records.
- Retrieve and view book information.
- Update existing book details.
- Delete book records.

These operations help administrators maintain organized and updated library information.

### 4. Book Issue Management

The application includes a separate module for managing book issue records.

- Maintain book issue information.
- Associate issue records with books and users.
- Process book issue-related operations.
- Store transaction information in the database.

### 5. Authentication and Security

Security is an important part of the application.

- Separate Admin and User roles.
- Authentication using Spring Security.
- Role-based authorization.
- Password encryption using BCrypt.
- User registration and login.
- Password reset functionality.
- Restricted access to protected application routes.

### 6. Exception Handling

The application includes centralized exception handling to manage errors and provide structured responses when operations fail.

## How the Application Works

The application follows a layered architecture in which each component has a specific responsibility.

**Step 1: User Interaction**

Users access the application through a web browser and interact with the available pages.

**Step 2: Authentication**

Users register or log in using their credentials. Spring Security handles authentication and verifies access permissions.

**Step 3: Role-Based Access**

After authentication, the application identifies whether the account belongs to an Admin or a User and restricts access according to the assigned role.

**Step 4: Request Processing**

The controller receives requests from the frontend and forwards the required operations to the service layer.

**Step 5: Business Logic**

The service layer processes the application logic and communicates with the repository layer.

**Step 6: Database Operations**

Spring Data JPA interacts with the MySQL database to store, retrieve, update, and delete records.

**Step 7: Response**

The application returns the processed information to the frontend, where it is displayed to the user.

## Application Architecture

```text
             Admin / User
                  |
                  v
              Web Browser
                  |
                  v
          HTML, CSS, JavaScript
                  |
                  v
             Spring Boot
                  |
                  v
            Spring Security
                  |
                  v
              Controller
                  |
                  v
             Service Layer
                  |
                  v
            Repository Layer
                  |
                  v
           Spring Data JPA
                  |
                  v
             MySQL Database
```

## Technologies Used

### Backend

| Technology | Purpose |
|---|---|
| Java 17 | Core programming language |
| Spring Boot | Backend application development |
| Spring MVC | Handles web requests and responses |
| Spring Security | Authentication and authorization |
| Spring Data JPA | Database operations |
| Hibernate | Object-relational mapping |
| Maven | Dependency and build management |

### Frontend

| Technology | Purpose |
|---|---|
| HTML5 | Structures web pages |
| CSS3 | Styles the application interface |
| JavaScript | Handles client-side interactions |
| Thymeleaf | Renders dynamic HTML pages |

### Database and Deployment

| Technology | Purpose |
|---|---|
| MySQL | Stores application data |
| MySQL Connector/J | Connects Java with MySQL |
| Docker | Containerizes the application |
| Render | Hosts the application |
| Git | Version control |
| GitHub | Source code management |

## Project Structure

```text
library-management/
|
|-- src/
|   |-- main/
|   |   |-- java/com/library/management/
|   |   |   |
|   |   |   |-- config/
|   |   |   |-- controller/
|   |   |   |-- dto/
|   |   |   |-- exception/
|   |   |   |-- model/
|   |   |   |-- repository/
|   |   |   |-- service/
|   |   |   |
|   |   |   |-- LibraryManagementApplication.java
|   |   |
|   |   |-- resources/
|   |       |-- static/css/
|   |       |-- templates/
|   |       |-- application.properties
|   |
|   |-- test/
|
|-- Dockerfile
|-- pom.xml
|-- mvnw
|-- mvnw.cmd
```

## Installation and Setup

### Prerequisites

Make sure the following software is installed:

- Java Development Kit (JDK) 17 or later.
- MySQL Server.
- Visual Studio Code or another Java IDE.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/parepallisai59/Library-Management-System.git
```

### 2. Navigate to the Project Directory

```bash
cd Library-Management-System/library-management
```

### 3. Create the Database

Open MySQL and execute the following query:

```sql
CREATE DATABASE library_management;
```

### 4. Configure Database Connection

Open the `application.properties` file located inside:

`src/main/resources/application.properties`

Configure the database connection:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/library_management
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

Replace the placeholder values with your MySQL credentials. Do not upload actual database passwords to GitHub.

### 5. Run the Application

For Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

Alternatively, run:

```bash
mvn spring-boot:run
```

### 6. Access the Application

Open your browser and visit:

```text
http://localhost:8080
```

## Deployment

The application is containerized using Docker and deployed on Render.

The deployment process involves maintaining the source code in GitHub, building the application using Docker, and hosting the resulting application on Render.

Live Application: https://library-management-1-ty4o.onrender.com

## Learning Outcomes

Through this project, I gained practical experience in:

- Developing backend applications using Java and Spring Boot.
- Implementing CRUD operations using Spring Data JPA.
- Connecting a Java application with a MySQL database.
- Understanding layered architecture and separation of concerns.
- Implementing authentication and role-based authorization.
- Developing and integrating REST-based backend functionality.
- Working with controllers, services, repositories, models, and DTOs.
- Handling application exceptions.
- Managing dependencies using Maven.
- Using Git and GitHub for version control.
- Deploying applications using Docker and Render.

## Future Enhancements

The following improvements can be considered for future versions:

- Advanced book search and filtering.
- Book availability tracking.
- Automated notifications for overdue books.
- Fine calculation for late returns.
- Book reservation functionality.
- Administrative reports and analytics.
