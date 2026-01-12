# Employee Management System (EMS)

A simple **full-stack Employee Management System** built for learning purposes, following **industry-standard software engineering practices**.

This project is designed to simulate a **real-world enterprise application**, covering backend, frontend, security, DevOps, and deployment concepts.

---

## 🚀 Tech Stack

### Backend

* Java 17
* Spring Boot
* Spring Data JPA
* Spring Security
* JWT (JSON Web Token) Authentication
* MySQL
* Maven

### Frontend

* React
* JavaScript
* Axios
* React Router

### DevOps & Tools

* Git & GitHub (GitFlow-style branching)
* Docker & Docker Compose
* AWS deployment (EC2, RDS, S3)
* JUnit & Mockito (backend testing)
* Jest & React Testing Library (frontend testing)

---

## 📌 Features

### 🔐 Authentication & Authorization

* JWT-based authentication
* Secure login endpoint
* Role-based access control (`ADMIN`, `USER`)
* Stateless REST API security

---

### 👤 Employee Management

* Create employee
* Update employee
* Delete employee
* View employee details
* List all employees
* Assign employees to departments

---

### 🏢 Department Management

* Create department
* Update department
* Delete department
* List departments

---

## 🏗 Project Structure

```
employee-management-system/
 ├── backend/     # Spring Boot REST API
 ├── frontend/    # React application
 ├── LICENSE.txt
 └── README.md
```

---

## 🌿 Git Branching Strategy

This project follows a **GitFlow-style branching model**:

* `main` – Production-ready code
* `develop` – Active development branch
* `feature/*` – Feature-specific branches

---

## 🔐 Security Overview

* Uses **JWT (JSON Web Tokens)** for authentication
* Stateless session management
* Passwords are securely hashed using BCrypt
* Protected API endpoints under `/api/**`
* Public endpoints limited to authentication APIs

---

## ⚙️ How to Run Locally

### Backend

```bash
cd backend
./mvnw spring-boot:run
```

Backend runs on:

```
http://localhost:8080
```

---

### Frontend

```bash
cd frontend
npm install
npm start
```

Frontend runs on:

```
http://localhost:3000
```

---

## 🧪 Testing

### Backend
- Unit testing with JUnit and Mockito for service and security layers

### Frontend
- Component and interaction testing with Jest and React Testing Library


---

## 📦 Future Enhancements

* Dockerize backend, frontend, and database
* CI/CD pipeline using GitHub Actions
* AWS deployment (EC2, RDS, S3)
* API documentation using Swagger / OpenAPI
* Pagination and sorting
* Centralized logging and monitoring

---

## 🎯 Purpose of This Project

This project is built to:

* Learn **industry-standard project structure**
* Practice **secure REST API development**
* Understand **JWT authentication and Spring Security**
* Gain experience with **Git workflows, testing, Docker, and cloud deployment**
* Build a **portfolio-ready full-stack application**

---

## 📄 License

This project is licensed under the MIT License.
See the [LICENSE](./LICENSE.txt) file for details.

---

## 👤 Author

**Sohan Wijemanna**  
Java Enthusiast | Full-Stack Developer | Lifelong Learner | AI & ML Enthusiast