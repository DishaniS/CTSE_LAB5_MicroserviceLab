# Microservices Lab

## Technologies Used
- Spring Boot
- Spring Cloud Gateway
- Docker
- Docker Compose
- Postman

## Services
- Item Service - Port 8081
- Order Service - Port 8082
- Payment Service - Port 8083
- API Gateway - Port 8080

## How to Run

### 1. Build JAR files
Run in each service folder:
mvn clean package -DskipTests

### 2. Start containers
docker-compose build
docker-compose up -d

### 3. Stop containers
docker-compose down

## API Endpoints
- GET /items
- POST /items
- GET /items/{id}
- GET /orders
- POST /orders
- GET /orders/{id}
- GET /payments
- POST /payments/process
- GET /payments/{id}

## Screenshots
See the `screenshots` folder for Docker and Postman evidence.