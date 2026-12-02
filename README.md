University Management System (UMS) <br>
<br>
A full-stack University Management System built with ASP.NET Core Web API, Clean Architecture, Entity Framework Core, SQL Server, and React. <br>
The system provides a platform for managing university operations, with role-based access for university leadership, school directors, professors, and students. <br>
<br>
<br>
The University Management System is designed around a hierarchical university structure. Each user has access to functionality based on their role and responsibilities. <br>
The project follows a layered architecture to separate business logic, data access, and API concerns, making the application easier to maintain and extend. <br>
<br>
<br>
\*  Tech Stack <br>
<br>
\-  Backend <br>
C# <br>
ASP.NET Core Web API (.NET 10) <br>
Entity Framework Core <br>
SQL Server <br>
JWT Authentication <br>
Role-Based Authorization <br>
Generic Repository Pattern <br>
Clean Architecture <br>
<br>
\-  Frontend <br>
React 19 <br>
React Router <br>
Vite <br>
JavaScript <br>
CSS <br>
<br>
<br>
<br>
\*  User Roles <br>
The system supports four main roles: <br>
<br>
\-  President <br>
Manages schools and their directors and oversees university-level information and statistics. <br>
<br>
\-  Director <br>
Manages school-level operations, including students and academic assignments. <br>
<br>
\-  Professor <br>
Accesses assigned academic information and manages student grades. <br>
<br>
\-  Student <br>
Views personal academic information, courses, and grades. <br>
<br>
<br>
<br>
\*  Key Features <br>
<br>
\-  JWT-based authentication and authorization. <br>
\-  Role-based access control. <br>
\-  Separate dashboards for different user roles. <br>
\-  Management of schools, users, professors, students, courses, and enrollments. <br>
\-  Search, filtering, and pagination for data management. <br>
\-  Academic grade management. <br>
\-  Dashboard statistics. <br>
\-  Entity Framework Core database migrations. <br>
\-  Swagger API documentation. <br>
<br>
<br>
<br>
\*  Architecture <br>
The backend follows a Clean Architecture-inspired structure, separating responsibilities into four main layers.<br>
<br>
\-  Domain <br>
Contains the core entities and enums. <br>
<br>
\-  Application <br>
Contains business services, DTOs, and application interfaces. <br>
<br>
\-  Infrastructure <br>
Handles database access, Entity Framework Core configuration, and repository implementations. <br>
<br>
\-  API <br>
Exposes RESTful endpoints and configures authentication, authorization, dependency injection, and middleware. <br>
<br>
<br>
<br>
\*  Purpose <br>
This project was developed as a full-stack application to demonstrate practical skills in backend development, API design, database management, authentication, authorization, and frontend integration using the .NET and React ecosystems. <br>
