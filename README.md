University Management System (UMS)

A full-stack University Management System built with ASP.NET Core Web API, Clean Architecture, Entity Framework Core, SQL Server, and React.
The system provides a platform for managing university operations, with role-based access for university leadership, school directors, professors, and students.


The University Management System is designed around a hierarchical university structure. Each user has access to functionality based on their role and responsibilities.
The project follows a layered architecture to separate business logic, data access, and API concerns, making the application easier to maintain and extend.


\* Tech Stack

- Backend
C#
ASP.NET Core Web API (.NET 10)
Entity Framework Core
SQL Server
JWT Authentication
Role-Based Authorization
Generic Repository Pattern
Clean Architecture

- Frontend
React 19
React Router
Vite
JavaScript
CSS



* User Roles
The system supports four main roles:

- President
Manages schools and their directors and oversees university-level information and statistics.

- Director
Manages school-level operations, including students and academic assignments.

- Professor
Accesses assigned academic information and manages student grades.

- Student
Views personal academic information, courses, and grades.



* Key Features
  
- JWT-based authentication and authorization.
- Role-based access control.
- Separate dashboards for different user roles.
- Management of schools, users, professors, students, courses, and enrollments.
- Search, filtering, and pagination for data management.
- Academic grade management.
- Dashboard statistics.
- Entity Framework Core database migrations.
- Swagger API documentation.



* Architecture
The backend follows a Clean Architecture-inspired structure, separating responsibilities into four main layers.

- Domain
Contains the core entities and enums.

- Application
Contains business services, DTOs, and application interfaces.

- Infrastructure
Handles database access, Entity Framework Core configuration, and repository implementations.

- API
Exposes RESTful endpoints and configures authentication, authorization, dependency injection, and middleware.



* Purpose

This project was developed as a full-stack application to demonstrate practical skills in backend development, API design, database management, authentication, authorization, and frontend integration using the .NET and React ecosystems.
