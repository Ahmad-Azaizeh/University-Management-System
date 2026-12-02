# University Management System (UMS) 
<br>
A full-stack University Management System built with ASP.NET Core Web API, Clean Architecture, Entity Framework Core, SQL Server, and React. <br>
The system provides a platform for managing university operations, with role-based access for university leadership, school directors, professors, and students. <br>
<br>
<br>
The University Management System is designed around a hierarchical university structure. Each user has access to functionality based on their role and responsibilities. <br>
The project follows a layered architecture to separate business logic, data access, and API concerns, making the application easier to maintain and extend. <br>
<br>

## Tech Stack 

### Backend
- C# <br>
- ASP.NET Core Web API (.NET 10) <br>
- Entity Framework Core <br>
- SQL Server <br>
- JWT Authentication <br>
- Role-Based Authorization <br>
- Generic Repository Pattern <br>
- Clean Architecture <br>

### Frontend 
- React 19 <br>
- React Router <br>
- Vite <br>
- JavaScript <br>
- CSS <br>
<br>
<br>

## User Roles 
The system supports four main roles: <br>
### President 
Manages schools and their directors and oversees university-level information and statistics. <br>

### Director
Manages school-level operations, including students and academic assignments. <br>

### Professor 
Accesses assigned academic information and manages student grades. <br>

### Student
Views personal academic information, courses, and grades. <br>
<br>
<br>

### Key Features 
-  JWT-based authentication and authorization. <br>
-  Role-based access control. <br>
-  Separate dashboards for different user roles. <br>
-  Management of schools, users, professors, students, courses, and enrollments. <br>
-  Search, filtering, and pagination for data management. <br>
-  Academic grade management. <br>
-  Dashboard statistics. <br>
-  Entity Framework Core database migrations. <br>
-  Swagger API documentation. <br>
<br>
<br>

## Architecture 
The backend follows a Clean Architecture-inspired structure, separating responsibilities into four main layers.<br>
### Domain 
Contains the core entities and enums. <br>

### Application 
Contains business services, DTOs, and application interfaces. <br>

### Infrastructure 
Handles database access, Entity Framework Core configuration, and repository implementations. <br>

### API 
Exposes RESTful endpoints and configures authentication, authorization, dependency injection, and middleware. <br>
<br>
<br>

## Screenshots

### Login
![Login](screenshots/login-page.png)

### Professors Management
![Professors Management](screenshots/professors-management.png)

### Professor Grades
![Professor Grades](screenshots/grade-management.png)

### Student Enrollments
![Student Enrollments](screenshots/student-enrollments.webp)

## Purpose 
This project was developed as a full-stack application to demonstrate practical skills in backend development, API design, database management, authentication, authorization, and frontend integration using the .NET and React ecosystems. <br>
