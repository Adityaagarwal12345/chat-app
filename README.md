# 🚀 Scalable Real-Time Chat Application  
### MERN Stack + RabbitMQ + Microservices Architecture

A production-style **real-time chat application** built using the **MERN stack**, designed with a **microservices architecture** and **message-driven communication** using **RabbitMQ**.  
The system supports **user authentication, OTP-based email verification, real-time messaging**, and is structured to scale horizontally.

---

## 🧠 Project Overview

This project simulates how **modern scalable chat systems** are built in real-world applications.  
Instead of a monolithic backend, the application is divided into **independent services** that communicate asynchronously using **RabbitMQ queues**.

### Key Goals
- Demonstrate **microservices architecture**
- Implement **event-driven communication**
- Build a **real-time chat system**
- Show understanding of **backend scalability & system design**

---

## 🏗️ Architecture

### Microservices Breakdown

| Service | Responsibility | Port |
|------|----------------|------|
| **User Service** | User signup, login, JWT auth | `5000` |
| **Mail Service** | OTP email sending via SMTP | `5001` |
| **Chat Service** | Real-time chat, sockets, messages | `5002` |
| **Frontend** | Next.js UI | `3000` |
| **RabbitMQ** | Message broker | `5672 / 15672` |
| **MongoDB** | Database | `27017` |
| **Redis** | Caching / session support | `6379` |

---

## 🔁 Event-Driven Flow (OTP Example)

1. User signs up from frontend
2. **User Service** publishes OTP message to RabbitMQ queue (`send-otp`)
3. **Mail Service** consumes message
4. OTP email is sent via SMTP
5. User verifies OTP → account activated

✔️ Services are **loosely coupled**  
✔️ Failures don’t crash the entire system  

---

## 🛠️ Tech Stack

### Frontend
- **Next.js**
- **React**
- **Tailwind CSS**

### Backend
- **Node.js**
- **TypeScript**
- **Express.js**
- **Socket.IO**

### Infrastructure & Tools
- **RabbitMQ** (message broker)
- **MongoDB** (database)
- **Redis** (caching)
- **Docker** (containerized services)
- **Nodemailer** (SMTP email service)
- **JWT** (authentication)

---

## ⚙️ How to Run the Project (Local Setup)

### 1️⃣ Clone the repository
```bash
git clone git@github.com:Adityaagarwal12345/chat-app.git
cd chat-app

docker run -d -p 27017:27017 --name mongodb mongo
docker run -d --name rabbitmq-container \
  -p 5672:5672 -p 15672:15672 \
  -e RABBITMQ_DEFAULT_USER=admin \
  -e RABBITMQ_DEFAULT_PASS=admin123 \
  rabbitmq:3-management
2️⃣ Start Infrastructure Services (Docker)
docker run -d -p 27017:27017 --name mongodb mongo
docker run -d --name rabbitmq-container \
  -p 5672:5672 -p 15672:15672 \
  -e RABBITMQ_DEFAULT_USER=admin \
  -e RABBITMQ_DEFAULT_PASS=admin123 \
  rabbitmq:3-management


RabbitMQ Dashboard → http://localhost:15672
Username: admin
Password: admin123

3️⃣ Backend Services
User Service
cd backend/user
npm install
npm run build
npm start

Mail Service
cd backend/mail
npm install
npm run build
npm start

Chat Service
cd backend/chat
npm install
npm run build
npm start

4️⃣ Frontend
cd frontend
npm install
npm run build
npm start


Frontend runs on 👉 http://localhost:3000

