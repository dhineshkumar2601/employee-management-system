# 🚀 Cloud-Based Employee Management System

A Full Stack Employee Management System built using **Spring Boot** and **PostgreSQL**. This project demonstrates CRUD operations using REST APIs and follows a layered architecture (Controller, Service, Repository, Entity).

## 📌 Project Overview

The Employee Management System is designed to manage employee information efficiently. It allows users to create, view, update, and delete employee records through REST APIs.

This project is being developed as a real-world portfolio project and will be enhanced with authentication, React frontend, cloud deployment, and DevOps tools.

---

## 🛠️ Technologies Used

### Backend
- Java 17
- Spring Boot
- Spring Data JPA
- Maven

### Database
- PostgreSQL (Neon Cloud Database)

### API Testing
- Postman

### Version Control
- Git
- GitHub

---

## 📂 Project Structure

```
employee-management-system
│
├── controller
├── entity
├── repository
├── service
│   └── impl
├── resources
│   └── application.properties
└── EmployeeManagementSystemApplication.java
```

---

## ✨ Features

- Add Employee
- View All Employees
- View Employee by ID
- Update Employee
- Delete Employee
- RESTful APIs
- PostgreSQL Database Integration
- Layered Architecture

---

## 📡 REST API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/employees` | Create Employee |
| GET | `/employees` | Get All Employees |
| GET | `/employees/{id}` | Get Employee by ID |
| PUT | `/employees/{id}` | Update Employee |
| DELETE | `/employees/{id}` | Delete Employee |

---

## 📝 Sample JSON

```json
{
    "employeeName": "Dhinesh Kumar",
    "email": "dhinesh@gmail.com",
    "department": "Software Development",
    "salary": 50000
}
```

---

## ▶️ How to Run the Project

1. Clone the repository

```bash
git clone https://github.com/dhineshkumar2601/employee-management-system.git
```

2. Open the project in IntelliJ IDEA.

3. Configure PostgreSQL connection in `application.properties`.

4. Run:

```
EmployeeManagementSystemApplication.java
```

5. Open Postman and test the APIs.

---

## 🧪 API Testing

This project was tested using **Postman**.

Example:

```
GET http://localhost:8080/employees
```

---

## 🚧 Future Enhancements

- DTO Layer
- Validation
- Global Exception Handling
- Swagger API Documentation
- Pagination & Sorting
- Search APIs
- Spring Security
- JWT Authentication
- React Frontend
- Docker
- AWS Deployment
- Jenkins CI/CD Pipeline

---

## 👨‍💻 Author

**Dhinesh Kumar**

GitHub: https://github.com/dhineshkumar2601

LinkedIn: *(https://www.linkedin.com/in/hey-im-dk/)*

---

## ⭐ Support

If you like this project, consider giving it a ⭐ on GitHub.