#  Online Food Delivery System – Microservices Architecture

##  Project Overview

The **Online Food Delivery System** is a microservices-based application designed to manage online food ordering operations.

The project is divided into independent services, where each service handles a specific task. This makes the application easier to manage, maintain, test, and scale.

The system uses Docker Compose to run multiple services together.

##  Objectives

- Build an online food delivery system using microservices.
- Separate application functions into independent services.
- Manage food and order operations.
- Handle user-related operations.
- Run services using Docker containers.
- Test service performance and monitoring.

##  System Architecture

The project consists of three main microservices:

### 1. Food Service
- Manages food-related operations.
- Handles food information.
- Provides food service functionality.

### 2. Order Service
- Handles customer orders.
- Manages order-related operations.
- Processes food ordering requests.

### 3. User Service
- Handles user-related operations.
- Manages user information.
- Provides user service functionality.

## 🛠️ Technologies Used

- **Python** – Backend development
- **Flask** – Web framework
- **Docker** – Containerization
- **Docker Compose** – Multi-container management
- **REST APIs** – Communication between services

##  Project Structure

```text
Online-Food-Microservices/
│
├── food-service/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── order-service/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── user-service/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── docker-compose.yml
├── load_test.py
├── monitor_test.py
└── README.md
```

##  System Requirements

- Python 3.x
- Docker Desktop
- Docker Compose
- Git
- VS Code (recommended)

##  Installation and Setup

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Open Project Directory

```bash
cd Online-Food-Microservices
```

### Step 3: Build and Start Services

```bash
docker-compose up --build
```

This command builds the Docker images and starts the configured microservices.

### Step 4: Check Running Containers

```bash
docker ps
```

### Step 5: Stop All Services

```bash
docker-compose down
```

##  Testing

The project includes testing scripts:

**Load Testing**
```bash
python load_test.py
```

Used to test application behavior under multiple requests.

**Monitoring Testing**
```bash
python monitor_test.py
```

Used to check service monitoring and behavior.

##  Key Features

- Microservices-based architecture
- Independent food, order, and user services
- Docker containerization
- Multi-container deployment
- Service-level testing
- Load testing support
- Monitoring support

##  Advantages

- **Scalability:** Individual services can be scaled independently.
- **Maintainability:** Each service has separate code.
- **Flexibility:** Services can be developed and updated independently.
- **Fault Isolation:** Issues in one service can be isolated from others.
- **Deployment:** Docker simplifies application deployment.

##  Future Enhancements

- Online payment integration
- Customer authentication
- Restaurant management
- Delivery tracking
- Database integration
- Kubernetes deployment
- Advanced monitoring and logging

## Project Graphs
<img width="1360" height="842" alt="Concurrency_vs_throughput" src="https://github.com/user-attachments/assets/f8d35444-a303-47a7-a071-f1846863b60d" />
<img width="1347" height="821" alt="Concurrency_vs_memory" src="https://github.com/user-attachments/assets/8c331593-2ef8-4609-a4f1-1b2cb763d5d6" />
<img width="1340" height="831" alt="Concurrency_vs_cpu" src="https://github.com/user-attachments/assets/0d14a3a8-ae62-4e80-bb7a-bd48f9df8f34" />
<img width="1335" height="800" alt="Concurrency_vs_Responsetime" src="https://github.com/user-attachments/assets/83493511-f18b-4878-9e64-343d0f511fbc" />

##  Project Information

**Project Name:** Online Food Delivery System – Microservices Architecture

**Domain:** Cloud Computing / Microservices

**Architecture:** Microservices

**Backend:** Python and Flask

**Containerization:** Docker

---

##  Conclusion

The Online Food Delivery System demonstrates how a traditional application can be divided into independent microservices.

By using Docker and Docker Compose, the project provides a simple and flexible way to deploy and manage multiple services independently.
