# 🏋️ Fitness AI — Microservices Backend
 
An AI-powered fitness tracking backend built with **Java, Spring Boot and Spring Cloud** using a microservices architecture.
Users log their workouts, the activity is sent asynchronously through **RabbitMQ** to an **AI Service**, which asks **Google Gemini** for personalised recommendations. Everything sits behind an **API Gateway** secured with **Keycloak (OAuth 2.0)**.
 
---
 
## 📌 Table of Contents
- [Features](#-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Modules and Ports](#-modules-and-ports)
- [How It Works (Request Flows)](#-how-it-works-request-flows)
- [How I Built It (Step by Step)](#-how-i-built-it-step-by-step)
- [Authentication with Keycloak](#-authentication-with-keycloak)
- [API Reference and Postman Collection](#-api-reference-and-postman-collection)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Future Improvements](#-future-improvements)
- [Author](#-author)
 
---
 
## ✨ Features
 
- User registration and profile management (MySQL)
- Activity tracking with flexible extra metrics such as distance, speed and heart rate (MongoDB)
- Asynchronous processing of activities using RabbitMQ
- AI-generated recommendations per activity and per user using the Google Gemini API (MongoDB)
- Service discovery with Eureka
- Centralised configuration with Spring Cloud Config Server
- Single entry point with Spring Cloud API Gateway
- Authentication and authorisation with Keycloak using OAuth 2.0 (PKCE flow)
- Keycloak user synchronised with the User Service database
 
---
 
## 🏗️ Architecture
 
![Architecture](docs/architecture.png)
 
```mermaid
flowchart LR
    C[Web / Mobile Client] --> G[API Gateway]
    G -- validate token --> K[Keycloak Auth Server]
    G --> U[User Service]
    G --> A[Activity Service]
    G --> R[AI Service]
    U --> M1[(MySQL)]
    A --> M2[(MongoDB)]
    A -- validate user --> U
    A -- publish activity --> Q{{RabbitMQ Queue}}
    Q -- consume --> R
    R --> M3[(MongoDB)]
    R -- prompt --> GM[Google Gemini API]
    CS[Config Server] -.-> U & A & R & G
    E[Eureka Server] -.-> U & A & R & G
```
 
**Infrastructure components:** RabbitMQ, Config Server and Eureka Server support every service.
 
---
 
## 🛠️ Tech Stack
 
| Area | Technology |
|---|---|
| Language / Framework | Java, Spring Boot |
| Build tool | Maven |
| API Gateway | Spring Cloud Gateway |
| Service discovery | Netflix Eureka |
| Configuration | Spring Cloud Config Server |
| Messaging | RabbitMQ |
| Security | Keycloak, OAuth 2.0 (PKCE flow), JWT |
| Relational DB | MySQL (User Service) |
| NoSQL DB | MongoDB (Activity Service, AI Service) |
| AI | Google Gemini API |
| API testing | Postman |
 
---
 
## 🧩 Modules and Ports
 
| Module | Responsibility | Database | Port |
|---|---|---|---|
| `gateway` | Single entry point, routing, token validation | none | `8080` |
| `userservice` | Register users, profile, validate user | MySQL | `8081` |
| `activityservice` | Create and fetch activities, publish to RabbitMQ | MongoDB | `8082` |
| `aiservice` | Consume activities, call Gemini, store and serve recommendations | MongoDB | <!-- VERIFY --> `8083` |
| `eureka` | Service registry | none | `8761` (default) <!-- VERIFY --> |
| `configserver` | Central configuration | none | `8888` (default) <!-- VERIFY --> |
 
> Each service has its **own database**, so services stay independent and loosely coupled.
 
---
 
## 🔄 How It Works (Request Flows)
 
**1. Logging an activity**
1. Client sends `POST /api/activities` through the Gateway.
2. The Gateway checks the Keycloak token and forwards the request.
3. Activity Service calls User Service to **validate the user**.
4. Activity is saved in MongoDB.
5. Activity data is **published to the RabbitMQ queue**.
 
**2. Generating a recommendation (asynchronous)**
1. AI Service **consumes** the activity message from RabbitMQ.
2. It builds a prompt from the activity data and sends it to the **Gemini API**.
3. The response is processed into a structured recommendation and saved in MongoDB.
4. The client later fetches it from the recommendation endpoints.
 
Because of the queue, the user does not wait for the AI call to finish.
 
---
 
## 🧱 How I Built It (Step by Step)
 
**Phase 1 — User Service**
- Created the Spring Boot project and set up the **User entity** with MySQL.
- Built the endpoints: register user, get profile, validate user.
 
**Phase 2 — Activity Service**
- Created a second service with its own **MongoDB** database.
- Built endpoints to create an activity, get all activities of a user, and get an activity by id.
- The user is identified through the `X-User-ID` header.
 
**Phase 3 — Service Discovery and Inter-service Communication**
- Set up the **Eureka Server** and registered all services as Eureka clients.
- Activity Service calls User Service by **service name** to validate a user before saving an activity.
 
**Phase 4 — AI Service**
- Created the AI Service with its own **MongoDB** database.
- Built the endpoints to fetch recommendations by user and by activity.
 
**Phase 5 — Asynchronous Communication with RabbitMQ**
- Set up RabbitMQ (queue, exchange and routing key).
- Activity Service **sends** the saved activity to RabbitMQ.
- AI Service **consumes** it from the queue.
 
**Phase 6 — Gemini Integration**
- Studied the Gemini API and prompt design.
- Built a prompt from the activity data, called Gemini, and **processed the response** into a clean recommendation object that is saved to the database.
 
**Phase 7 — Config Server**
- Moved the configuration of all services into the **Config Server**.
- Pointed each service to the Config Server so settings are managed in one place.
 
**Phase 8 — API Gateway**
- Set up **Spring Cloud Gateway** as the single entry point with routes to every service.
 
**Phase 9 — Security with Keycloak**
- Learned OAuth 2.0 and its flows, including **PKCE**.
- Set up Keycloak and an auth client, then **secured the Gateway** and tested it.
- Added the **Keycloak ID** to the User Service so Keycloak users and database users are linked.
- Understood how to **synchronise** Keycloak users with the User Service database.
 
---
 
## 🔐 Authentication with Keycloak
 
- **Keycloak** is the Auth Server. Users log in with the **OAuth 2.0 Authorization Code flow with PKCE**, which is the recommended flow for web and mobile clients.
- The client receives a **JWT access token** and sends it as `Authorization: Bearer <token>`.
- The **Gateway** validates the token before routing the request.
- A user created in Keycloak is **synchronised** to the User Service, and the **Keycloak ID** is stored in the user record. This way the same identity is used across Keycloak and the database.
 
---
 
## 📬 API Reference and Postman Collection
 
Import `postman/Fitness_MicroServices.postman_collection.json` into Postman.
Requests go through the Gateway (`http://localhost:8080`) unless stated otherwise.
 
### User Service
 
| Name | Method | URL | Notes |
|---|---|---|---|
| Register User | `POST` | `http://localhost:8080/api/users/register` | Create a user |
| Get Profile | `GET` | `http://localhost:8080/api/users/{userId}` | `userId` is a UUID |
| Validate User | `GET` | `http://localhost:8081/api/users/{userId}/validate` | Called directly on the User Service (used by Activity Service) |
 
Register request body:
```json
{
  "email": "abc@gmail.com",
  "password": "abcdefg",
  "firstName": "Sam",
  "lastName": "Eureka"
}
```
 
### Activity Service
 
| Name | Method | URL | Notes |
|---|---|---|---|
| Register Activity | `POST` | `http://localhost:8082/api/activities` | Create an activity |
| Get User Activity | `GET` | `http://localhost:8082/api/activities` | Header `X-User-ID: 1` |
| Get Activity By Id | `GET` | `http://localhost:8082/api/activities/{activityId}` | Header `X-User-ID: 1` |
 
Register activity request body:
```json
{
  "userId": 1,
  "type": "RUNNING",
  "duration": 30,
  "caloriesBurned": 300,
  "startTime": "2026-12-12T10:00:00",
  "additionalMetrics": {
    "distance": 5.2,
    "averageSpeed": 10.4,
    "maxHeartRate": 164
  }
}
```
 
### Recommendation (AI) Service
 
| Name | Method | URL |
|---|---|---|
| Get User Recommendations | `GET` | <!-- VERIFY --> `/api/recommendations/user/{userId}` |
| Get Activity Recommendations | `GET` | <!-- VERIFY --> `/api/recommendations/activity/{activityId}` |
 
> In the Postman collection the two recommendation requests are saved without a URL yet. Fill them in to match your controller.
 
---
 
## 🚀 Getting Started
 
**Prerequisites:** Java 17+, Maven, MySQL, MongoDB, RabbitMQ, Keycloak, a Google Gemini API key.
 
```bash
git clone https://github.com/SOHAMSABLE/Fitness_Ai.git
cd Fitness_Ai
```
 
Set the following (use environment variables, never commit secrets):
- MySQL URL, username and password (User Service)
- MongoDB URI (Activity and AI Service)
- RabbitMQ host, port, username and password
- Gemini API URL and key (AI Service)
- Keycloak realm and client details (Gateway)
 
**Startup order**
 
```bash
# 0. Start RabbitMQ, MySQL, MongoDB and Keycloak
 
# 1. Config Server
cd configserver && mvn spring-boot:run
 
# 2. Eureka Server
cd ../eureka && mvn spring-boot:run
 
# 3. Business services
cd ../userservice     && mvn spring-boot:run
cd ../activityservice && mvn spring-boot:run
cd ../aiservice       && mvn spring-boot:run
 
# 4. API Gateway (last)
cd ../gateway && mvn spring-boot:run
```
 
Check the Eureka dashboard to confirm every service is registered.
Keycloak and the Gateway should not share a port, so run Keycloak on a different one. <!-- VERIFY -->
 
---
 
## 📁 Project Structure
 
```
Fitness_Ai/
├── activityservice/   # activities, MongoDB, RabbitMQ producer
├── aiservice/         # RabbitMQ consumer, Gemini, MongoDB
├── configserver/      # centralised configuration
├── eureka/            # service discovery
├── gateway/           # API gateway + security
├── userservice/       # users, MySQL, Keycloak sync
├── docs/architecture.png
├── postman/Fitness_MicroServices.postman_collection.json
├── .gitignore
└── README.md
```
 
---
 
## 🔮 Future Improvements
 
- Add a frontend (React) using the PKCE login flow
- Dockerise every service with Docker Compose
- Add circuit breaker and retry with Resilience4j
- Add Swagger / OpenAPI documentation
- Add unit and integration tests
- Add centralised logging and distributed tracing
 
---
 
## 👤 Author
 
**Soham Sable** — [@SOHAMSABLE](https://github.com/SOHAMSABLE)
 
