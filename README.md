# Job Portal Service

A scalable backend service for a job portal platform that supports job postings, user authentication, job search, and application workflows. Built using Spring Boot with RESTful APIs and designed following microservices principles.

---

## 🚀 Features

* 🔐 User authentication & authorization (JWT-based)
* 👨‍💼 Role-based access (Recruiter / Candidate)
* 📄 Job posting & management APIs
* 🔍 Job search with filtering & pagination
* 📬 Application submission & tracking
* ⚡ RESTful API design with proper exception handling
* 🐳 Dockerized setup with `docker-compose`
* 📊 Production-ready project structure

---

## 🛠 Tech Stack

* **Backend:** Java, Spring Boot
* **Database:** PostgreSQL (or MySQL)
* **Build Tool:** Maven
* **Containerization:** Docker, Docker Compose
* **API Style:** REST
* **Version Control:** Git, GitHub

---

## 📁 Project Structure

```
job-portal-service/
│── src/
│   ├── main/
│   │   ├── java/...        # Controllers, Services, Repositories
│   │   └── resources/      # application.properties
│── pom.xml
│── compose.yml
│── mvnw / mvnw.cmd
│── .gitignore
```

---

## ⚙️ Getting Started

### 1. Clone the repository

```
git clone https://github.com/pc/1006/job-portal-service.git
cd job-portal-service
```

### 2. Run using Docker

```
docker-compose up --build
```

### 3. Run locally (without Docker)

```
./mvnw spring-boot:run
```

---

## 🔗 API Endpoints (Sample)

| Method | Endpoint       | Description            |
| ------ | -------------- | ---------------------- |
| POST   | /auth/register | Register user          |
| POST   | /auth/login    | Authenticate user      |
| GET    | /jobs          | Get all jobs           |
| POST   | /jobs          | Create job (Recruiter) |
| POST   | /applications  | Apply to job           |

---

## 🧠 System Design Highlights

* Layered architecture (Controller → Service → Repository)
* Stateless authentication using JWT
* Scalable API design with pagination & filtering
* Containerized deployment using Docker
* Separation of concerns for maintainability

---

## 📌 Future Improvements

* 🔁 Add caching (Redis)
* 📈 Add rate limiting
* 🧠 Job recommendation system (ML)
* ☁️ Deploy on AWS (ECS / EC2)
