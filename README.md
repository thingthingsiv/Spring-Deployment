# Spring Boot Deployment with Kubernetes

## Overview
This project is a Spring Boot RESTful application deployed using Kubernetes and PostgreSQL. It demonstrates:
- Containerizing a Spring Boot application
- Deploying to a Kubernetes cluster (Minikube)
- Exposing the application via Ingress
- Testing endpoints with Swagger UI

## Project Structure
```
Config/
├── ingress.yaml
├── postgres-statefulset.yaml
└── spring-deployment.yaml
sample-restful-jpa/   # Spring Boot application
```

## How to Run

### 1. Start Minikube
```bash
minikube start
```

### 2. Deploy PostgreSQL
```bash
kubectl apply -f Config/postgres-statefulset.yaml
```

### 3. Deploy Spring Boot app
```bash
kubectl apply -f Config/spring-deployment.yaml
```

### 4. Setup Ingress
```bash
kubectl apply -f Config/ingress.yaml
```

### 5. Map Minikube IP in /etc/hosts
```bash
192.168.49.2 spring.local
```

## Test API

### Swagger UI
Open in browser:
```
http://localhost:8080/swagger-ui/index.html
```

### Curl GET products
```bash
curl http://spring.local/api/v1/products
```

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/products` | Retrieve all products |
| POST | `/api/v1/products` | Create a new product |
| PUT | `/api/v1/products/{id}` | Update a product |
| DELETE | `/api/v1/products/{id}` | Delete a product |

## Notes
- Use `./gradlew build -x test` if PostgreSQL is not running
- Keep port-forward running to access Swagger UI if deployed in Minikube
