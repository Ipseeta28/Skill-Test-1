# Containerized Node.js Microservices with Docker Compose

This project containerizes three Node.js (Express) microservices and runs them together with Docker Compose on a shared bridge network.

| Service | Container name | Port | Endpoints |
|---|---|---|---|
| User Service | `user-service` | 3000 | `/users`, `/health` |
| Product Service | `product-service` | 3001 | `/products`, `/health` |
| Gateway Service | `gateway-service` | 3003 | `/api/users`, `/api/products`, `/health` |

```
                    ┌──────────── microservices-net (bridge) ────────────┐
 localhost:3003 ──► │  gateway-service ──► user-service:3000             │
                    │                  └─► product-service:3001          │
 localhost:3000 ──► │  user-service                                      │
 localhost:3001 ──► │  product-service                                   │
                    └────────────────────────────────────────────────────┘
```

The gateway reaches the other services by their Compose service names (`http://user-service:3000`, `http://product-service:3001`). Docker's embedded DNS resolves these names on the `microservices-net` network.

---

## Project structure

```
submission/
├── user-service/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── app.js
│   └── package.json
├── product-service/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── app.js
│   └── package.json
├── gateway-service/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── app.js
│   └── package.json
├── screenshots/
│   ├── 01-compose-build.jpg
│   ├── 02-services-running-and-tested.jpg
│   └── 03-docker-desktop.jpg
├── docker-compose.yml
└── README.md
```

The `app.js` and `package.json` files come unchanged from the provided source code. They're included so that `docker compose up` works directly from this folder.

---

## Dockerfile design

All three Dockerfiles follow the same pattern:

| Instruction | Purpose |
|---|---|
| `FROM node:22-alpine` | Official Node.js LTS image on Alpine Linux (small, about 50 MB) |
| `WORKDIR /usr/src/app` | Sets the working directory inside the container |
| `COPY package*.json ./` + `RUN npm install --omit=dev` | Installs dependencies in their own layer, so rebuilds skip `npm install` unless `package.json` changes |
| `COPY . .` | Copies the application source (`.dockerignore` keeps any local `node_modules` out) |
| `USER node` | Runs the app as the unprivileged `node` user rather than root |
| `EXPOSE <port>` | Documents the port the service listens on (3000 / 3001 / 3003) |
| `CMD ["node", "app.js"]` | Starts the service (exec form, so the process receives stop signals correctly) |

## Docker Compose design

- **Services:** `user-service`, `product-service` and `gateway-service`, each built from its own folder.
- **Port mappings:** `3000:3000`, `3001:3001` and `3003:3003`.
- **Shared network:** a user-defined bridge network named `microservices-net`, which gives name-based service discovery between containers.
- **Health checks:** each service is probed on its `/health` endpoint with `wget`.
- **Start-up order:** the gateway waits (`depends_on` with `condition: service_healthy`) until the User and Product services are healthy.
- **Restart policy:** `unless-stopped`.

---

## Setup instructions

### Prerequisites
- Docker Desktop (or Docker Engine) with Docker Compose v2. Check with:
  ```bash
  docker --version
  docker compose version
  ```
- Ports 3000, 3001 and 3003 free on the host.

### Build and run
```bash
cd submission
docker compose up --build
```
To run in the background instead:
```bash
docker compose up --build -d
```
The legacy `docker-compose up --build` command works the same way if you have Compose v1 installed.

### Check status
```bash
docker compose ps
```
All three containers should show `Up (healthy)`.

### Stop and clean up
```bash
docker compose down          # stop and remove containers + network
docker compose down --rmi local   # also remove the built images
```

---

## How to test each service

### User Service (port 3000)
```bash
curl http://localhost:3000/health
# {"status":"User Service is healthy"}

curl http://localhost:3000/users
# [{"id":1,"name":"John Doe"},{"id":2,"name":"Jane Smith"}]
```

### Product Service (port 3001)
```bash
curl http://localhost:3001/health
# {"status":"Product Service is healthy"}

curl http://localhost:3001/products
# [{"id":1,"name":"Laptop","price":999},{"id":2,"name":"Phone","price":699}]
```

### Gateway Service (port 3003)
```bash
curl http://localhost:3003/health
# {"status":"Gateway Service is healthy"}

curl http://localhost:3003/api/users       # proxied to user-service
curl http://localhost:3003/api/products    # proxied to product-service
```
A successful `/api/users` or `/api/products` response through the gateway proves that the containers can talk to each other over `microservices-net`.

You can also open any of these URLs in a browser, for example http://localhost:3003/api/products.

### Verify the shared network
```bash
docker network inspect microservices-net
```
The output should list all three containers under `Containers`.

> **Note:** the provided gateway code also defines `/api/orders`, which calls an `order-service` on port 3002. That service is outside the scope of this assignment, so `/api/orders` returns `{"error":"Error fetching orders"}`. This is expected.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Bind for 0.0.0.0:3000 failed: port is already allocated` | Another process or container is using the port | Find it with `lsof -i :3000` (macOS/Linux) or `netstat -ano \| findstr :3000` (Windows) and stop it, or change the host side of the mapping, e.g. `"4000:3000"` |
| Gateway returns `{"error":"Error fetching users"}` | User/Product service isn't running yet, or isn't on the same network | `docker compose ps` to check status; `docker compose logs user-service`; confirm all services are on `microservices-net` with `docker network inspect microservices-net` |
| Container exits immediately | Error in the app or a missing dependency | `docker compose logs <service>` to read the error |
| Code changes don't show up | An old image is being reused | `docker compose up --build`, or `docker compose build --no-cache` |
| `Cannot connect to the Docker daemon` | Docker Desktop isn't running | Start Docker Desktop and wait until it reports *Engine running* |
| `npm install` fails during build | No internet access, or an npm registry issue | Check your connection and retry the build |
| Gateway stuck in `Created` / waiting | The User or Product health check is failing | `docker inspect --format '{{json .State.Health}}' user-service` shows the health-check log |
| `docker-compose: command not found` | Only Compose v2 is installed | Use `docker compose` (with a space) |

Useful commands:
```bash
docker compose logs -f                 # follow logs from all services
docker compose logs gateway-service    # logs for one service
docker exec -it user-service sh        # shell inside a container
docker compose restart product-service # restart a single service
```

---

## Screenshots

All screenshots were taken on macOS (Apple Silicon) with Docker Desktop.

### 1. `docker compose up --build -d`: images built, network created, containers starting
All three images are built, the `microservices-net` bridge network is created, and the User and Product services wait for their health checks before the gateway starts.

![docker compose up --build](screenshots/01-compose-build.jpg)

### 2. All services running and tested
- `docker compose up` finishes with **7/7** steps done: product-service and user-service are **Healthy**, and gateway-service has **Started**.
- `docker compose ps` shows all three containers **Up** with ports `3000`, `3001` and `3003` mapped to `localhost`.
- The four curl tests all return data:
  - `localhost:3000/users`: users list straight from User Service
  - `localhost:3001/products`: products list straight from Product Service
  - `localhost:3003/api/users`: the same users, fetched by the gateway over `microservices-net`
  - `localhost:3003/api/products`: the same products, fetched by the gateway over `microservices-net`

![services running and tested](screenshots/02-services-running-and-tested.jpg)

### 3. Docker Desktop: the `submission` Compose project
Docker Desktop shows the three containers (`user-service`, `product-service`, `gateway-service`) grouped under the `submission` project, each running with its port mapping (`3000:3000`, `3001:3001`, `3003:3003`). The combined log on the right shows each service's start-up message.

![Docker Desktop](screenshots/03-docker-desktop.jpg)
