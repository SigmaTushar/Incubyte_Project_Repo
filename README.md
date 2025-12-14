# Incubyte_Project_Repo
This repo has the code and description of the project from incubyte. 
The Sweet Shop Management System is a full-stack web application designed to efficiently manage the operations of a sweet shop, including user authentication, inventory management, and purchasing workflows. The system provides a secure, scalable, and user-friendly platform for both customers and administrators.

The application follows a modern layered architecture, separating concerns between the frontend user interface, backend business logic, and database persistence. It is developed using React for the frontend and Spring Boot for the backend, with PostgreSQL as the relational database and JWT-based authentication for security.
.User Authentication & Authorization

Users can register and log in using secure credentials.

Authentication is implemented using JWT tokens, ensuring protected access to sensitive APIs.

Role-based access control is supported:

Customers can view and purchase sweets.

Admin users can add, update, restock, and delete sweets.

.Sweet Inventory Management

Each sweet contains:

Unique ID

Name

Category

Price

Available quantity

Admins can:

Add new sweets

Update existing sweet details

Restock inventory

Remove sweets from the system

Customers can:

View all available sweets

Search sweets by name, category, or price range

Purchase sweets (quantity automatically decreases)

🛒 Purchasing Workflow

The system prevents purchases when stock reaches zero.

Inventory updates happen in real time after every purchase.

Business rules are enforced in the service layer to ensure data consistency and reliability.

.Frontend Experience

Built as a Single Page Application (SPA) using React.

Clean and responsive UI with:

Login and registration pages

Sweet listing dashboard

Purchase buttons with real-time stock validation

Admin management screens

Uses a centralized API service layer (Axios) for clean communication with the backend.

 .Backend Architecture

Developed using Spring Boot with a layered structure:

Controller Layer – Handles REST API requests

Service Layer – Implements business logic

Repository Layer – Manages database operations using JPA

Follows RESTful API standards and clean coding principles.

Designed with Test-Driven Development (TDD) in mind, enabling reliable and maintainable code.
