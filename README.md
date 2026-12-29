# Microservices Containerization with Docker and Docker Compose

![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-24-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-Backend-000000?logo=express)
![Testing](https://img.shields.io/badge/Runtime_Checks-13%2F13_Passed-success)

## 1. Project Overview

This project demonstrates the containerization, orchestration,
networking, and functional testing of a Node.js microservices
application using Docker and Docker Compose.

The application consists of four independently containerized
microservices connected through a shared Docker bridge network.

## 2. Project Objectives

- Create individual Dockerfiles for each microservice.
- Build lightweight container images using Node.js Alpine.
- Orchestrate multiple containers using Docker Compose.
- Enable service-name-based communication through Docker networking.
- Validate application health and API functionality.
- Document deployment, testing, troubleshooting, and cleanup.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Node.js 24 Alpine | Container runtime base image |
| Express.js | REST API development |
| Axios | Inter-service HTTP communication |
| Docker | Application containerization |
| Docker Compose | Multi-container orchestration |
| Docker Bridge Network | Internal service communication |
| cURL | API testing |
| Git and GitHub | Version control |

## 4. Application Architecture

```mermaid
flowchart TD
    Client[Client / cURL / Browser]
    Client -->|HTTP 3003| Gateway

    subgraph DockerNetwork[Docker Bridge Network]
        Gateway[API Gateway - 3003]
        User[User Service - 3000]
        Product[Product Service - 3001]
        Order[Order Service - 3002]

        Gateway -->|GET /users| User
        Gateway -->|GET /products| Product
        Gateway -->|GET /orders| Order
        Gateway -->|POST /orders| Order
    end
```

The API Gateway forwards client requests to the appropriate
backend service using Docker service names.

## 5. Microservices Overview

| Service | Port | Responsibility |
|---|---:|---|
| User Service | 3000 | Provides user information |
| Product Service | 3001 | Provides product information |
| Order Service | 3002 | Creates and retrieves orders |
| Gateway Service | 3003 | Routes requests to backend services |

## 6. Project Structure

```text
Microservices-Containerization/
├── Microservices/
│   ├── gateway-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   ├── order-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   ├── product-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   └── user-service/
│       ├── app.js
│       ├── package.json
│       └── Dockerfile
├── docs/
│   ├── logs/
│   └── screenshots/
├── docker-compose.yml
├── .gitignore
├── LICENSE
└── README.md
```

## 7. Prerequisites

- Docker Desktop or Docker Engine
- Docker Compose V2
- Git
- cURL
- Available host ports 3000, 3001, 3002 and 3003

Verify Docker installation:

```bash
docker version
docker compose version
```

## 8. Dockerfile Implementation

Each microservice has an independent Dockerfile.

Example: User Service

```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install --omit=dev

COPY . .

EXPOSE 3000

CMD ["node", "app.js"]
```

### Dockerfile Design Decisions

- Alpine-based image reduces base image overhead.
- A dedicated working directory organizes application files.
- Dependency installation is separated from source code copying
  to improve Docker layer caching.
- Only production dependencies are installed.
- Each service exposes its respective application port.

The source repository does not provide package lockfiles.
Therefore, npm install is used instead of npm ci.

## 9. Docker Compose Configuration

Docker Compose manages all four services using a common
bridge network named microservices-network.

The configuration provides:

- Independent image builds.
- Host-to-container port mappings.
- Service-name-based DNS resolution.
- Gateway startup dependencies.
- Shared container networking.

The depends_on configuration controls startup order but does
not guarantee application readiness.

## 10. Deployment Instructions

Run the following commands from the directory containing
docker-compose.yml.

### Validate configuration

```bash
docker compose config
```

### Build images and start containers

```bash
docker compose up --build -d
```

### Verify running containers

```bash
docker compose ps
```

### Inspect application logs

```bash
docker compose logs --tail=20
```

## 11. API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | localhost:3000/health | User Service health |
| GET | localhost:3001/health | Product Service health |
| GET | localhost:3002/health | Order Service health |
| GET | localhost:3003/health | Gateway Service health |
| GET | localhost:3003/api/users | Retrieve users |
| GET | localhost:3003/api/products | Retrieve products |
| GET | localhost:3003/api/orders | Retrieve orders |
| POST | localhost:3003/api/orders | Create an order |

## 12. Functional Testing

Testing performed on December 29, 2026.

### Health Endpoint Testing

```bash
for port in 3000 3001 3002 3003; do
  echo "Testing health endpoint on port $port"
  curl -sS -w '\nHTTP Status: %{http_code}\n' "http://localhost:$port/health"
done
```

All four services returned HTTP 200.

### Gateway API Testing

```bash
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders
```

The Gateway successfully retrieved user, product and order
information from the respective backend services.

### Order Creation

```bash
curl -sS -X POST http://localhost:3003/api/orders \
  -H "Content-Type: application/json" \
  -d '{"userId":1,"productId":1}' \
  -w '\nHTTP Status: %{http_code}\n'
```

Actual response:

```json
{
  "id": 1,
  "userId": 1,
  "productId": 1,
  "timestamp": "2026-12-29T15:22:29.038Z"
}
```

HTTP Status: 200

### Order Retrieval

```bash
curl -sS http://localhost:3003/api/orders \
  -w '\nHTTP Status: %{http_code}\n'
```

The previously created order was successfully retrieved.

## 13. Test Results

| Test | Passed | Result |
|---|---:|---|
| Container running status | 4/4 | PASS |
| Health endpoint testing | 4/4 | PASS |
| Gateway GET API testing | 3/3 | PASS |
| Order creation | 1/1 | PASS |
| Order retrieval | 1/1 | PASS |
| Total | 13/13 | PASS |

Additional validation:

- Docker Compose configuration validated successfully.
- Four Docker images built successfully.
- Shared Docker bridge network created.
- All four containers connected to the network.
- No errors observed in the inspected application startup logs.

## 14. Docker Network Verification

```bash
docker network inspect microservices-containerization_microservices-network
```

Observed container IP addresses:

| Service | Container IP |
|---|---|
| Product Service | 172.20.0.2/16 |
| User Service | 172.20.0.3/16 |
| Order Service | 172.20.0.4/16 |
| Gateway Service | 172.20.0.5/16 |

These addresses are dynamically assigned and may change
when containers are recreated. Application communication
uses Docker service names rather than hardcoded IP addresses.

## 15. Deployment Evidence

| Evidence | File |
|---|---|
| Container status | [View logs](docs/logs/01-container-status.txt) |
| Health checks | [View logs](docs/logs/02-health-checks.txt) |
| Gateway API tests | [View logs](docs/logs/03-gateway-api-tests.txt) |
| Order testing | [View logs](docs/logs/04-order-testing.txt) |
| Application logs | [View logs](docs/logs/05-application-logs.txt) |
| Network inspection | [View logs](docs/logs/06-network-inspection.txt) |
| Build and deployment | [View logs](docs/logs/07-build-output.txt) |

Evidence includes directly captured terminal logs and clearly
identified transcriptions of earlier successful test outputs.

## 16. Troubleshooting Guide

| Issue | Possible Cause | Resolution |
|---|---|---|
| Docker daemon unavailable | Docker Desktop stopped | Start Docker Desktop |
| Port already allocated | Another application uses the port | Identify and stop the conflicting application |
| Image build failure | Network or dependency issue | Check connectivity and build logs |
| YAML validation failure | Incorrect indentation | Run docker compose config |
| Gateway connection failure | Backend unavailable | Check container status and application logs |
| Service name resolution failure | Network configuration issue | Verify shared Docker network |
| Orders missing after restart | In-memory storage | Recreate test orders |

During testing, a JSON response was accidentally pasted into
Git Bash, resulting in command-not-found messages. This was
a terminal input error, not an application failure. Running
the correct cURL command successfully retrieved the order.

## 17. Known Limitations and Future Improvements

- Order data is stored in memory and is not persistent.
- Docker Compose startup dependencies do not include
  application readiness health checks.
- All service ports are published for local assessment testing.
- Authentication and HTTPS are not configured.
- Containers use the default image user.
- Dependency versions and container images should undergo
  security scanning before production deployment.

Future improvements include persistent database integration,
non-root containers, dependency lockfiles, container health
checks, resource limits, automated CI/CD, vulnerability scanning,
and Kubernetes deployment.

## 18. Cleanup Instructions

Stop and remove project containers and the Compose network:

```bash
docker compose down
```

Verify that project containers are removed:

```bash
docker compose ps -a
```

Optional: remove locally built project images when no longer needed.

```bash
docker compose down --rmi local
```

## 19. Learning Outcomes

- Docker image creation and layer caching.
- Multi-container application orchestration.
- Docker bridge networking and internal DNS.
- API Gateway communication patterns.
- REST API testing using cURL.
- Application troubleshooting and log analysis.
- Technical documentation and deployment evidence management.

## 20. Source Code Attribution

Original application repository:

https://github.com/mohanDevOps-arch/Microservices-Task

The original application source code is retained.
Dockerfiles, Docker Compose configuration, deployment
validation and documentation were added for this assessment.

## 21. Conclusion

All four microservices were successfully containerized,
deployed and tested using Docker and Docker Compose.

All 13 planned runtime checks passed, demonstrating
successful container execution, application availability,
inter-service communication and order processing.


## 22. Original Deployment Screenshots

The following screenshots were captured during the actual
deployment and functional testing on December 29, 2026.

### 22.1 Running Microservices in Docker Desktop

All four containers running with their respective port mappings
and successful application startup logs.

![Running Containers](docs/screenshots/01-running-containers.png)

### 22.2 User Service through API Gateway

Successful retrieval of user information through the Gateway.

![User API Response](docs/screenshots/02-gateway-users-api.png)

### 22.3 Product Service through API Gateway

Successful retrieval of product information through the Gateway.

![Product API Response](docs/screenshots/03-gateway-products-api.png)

### 22.4 Order Service through API Gateway

Successful retrieval of the previously created order,
including order ID, user ID, product ID and timestamp.

![Order API Response](docs/screenshots/04-gateway-orders-api.png)

