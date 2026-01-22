# Library Management System

The **Library Management System** is a web-based application designed to automate and streamline core library operations such as book cataloging, user management, and borrowing/return transactions.

The system provides librarians with an intuitive dashboard to manage daily activities efficiently while maintaining accurate records and reducing manual overhead.

This project follows a **Java MVC architecture** and demonstrates full-stack fundamentals including server-side rendering, database integration, and structured application layering.

---

## ✨ Key Features

### 📚 Book Management
- Add, update, delete, and view book records
- Manage book availability and metadata
- Support for book images and categorization

### 👥 User (Patron) Management
- Register and manage library patrons
- Update and maintain user information
- View patron borrowing history

### 🔄 Transaction Management
- Issue books to patrons
- Handle book returns and renewals
- Track active and completed transactions
- Maintain transaction audit records

### 🔍 Search & Discovery
- Search books by title, author, or category
- Search patrons and transaction records
- Optimized queries for faster retrieval

### 📊 Administration & Reporting
- Librarian dashboard for system overview
- View active loans and overdue items
- Basic reporting on library usage

---

## 🏗️ Architecture Overview

The application follows a **Model–View–Controller (MVC)** pattern to ensure separation of concerns and maintainability.

- **Model:** Java Beans and database access layer  
- **View:** JSP pages with HTML, CSS, and JavaScript  
- **Controller:** Centralized request handling and business logic  

---

## 🧩 Tech Stack

### Frontend
- HTML5  
- CSS3  
- JavaScript  
- JSP (JavaServer Pages)  
- Bootstrap (UI styling)  

### Backend
- Java  
- MVC Architecture  
- Servlets  
- JDBC for database connectivity  

### Database
- MySQL / SQL  
- Structured relational schema  
- Indexed queries for performance  

### Tools & Environment
- Apache Tomcat (Application Server)  
- Eclipse / IntelliJ IDEA  
- Git & GitHub for version control  

---

## ⚙️ Installation & Setup

### Prerequisites
- Java JDK 8+
- Apache Tomcat
- MySQL Server
- Git

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/rahulvattigunta/Library_Management.git


2. Import the project into your IDE (Eclipse / IntelliJ)

2. Configure the database:
   - Create a MySQL database
   - Run the SQL scripts located in:
     ```text
     WebContent/MySQL Files/
     ```

3. Update database credentials in the configuration files

4. Deploy the project on Apache Tomcat

5. Access the application in the browser:
   ```text
   http://localhost:8080/Library-Management-System

## ⚖️ Design Trade-offs & Decisions

- **JSP-based rendering** was chosen for simplicity and tight backend integration, trading off modern SPA behavior for clarity and ease of maintenance.
- **MVC architecture** improves scalability and readability but requires disciplined structure.
- **Relational database design** ensures transactional integrity at the cost of more rigid schema evolution.

---

## 📈 Scalability & Future Improvements

- Introduce REST APIs for frontend decoupling
- Migrate UI to a modern framework (React / Angular)
- Add authentication and role-based access control
- Implement pagination and caching for large datasets
- Improve reporting and analytics dashboards
- Containerize the application using Docker

---

## 🧪 Testing & Validation

- Manual functional testing for core application flows
- Validation logic at controller and database layers
- Error handling for invalid inputs and edge cases

---

## 📄 License

This project is intended for **educational and demonstration purposes**.  
You are free to modify and extend it as needed.

---

## 👨‍💻 Author

**Rahul Vattigunta**  
Software Engineer | Full-Stack & Backend Development

