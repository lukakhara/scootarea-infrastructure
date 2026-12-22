# ScootArea Infrastructure

Docker-based infrastructure for deploying and running the ScootArea full-stack web application.

This repository contains the Docker configuration and deployment setup for running ScootArea using Docker Compose. It provides a multi-container environment for the frontend, backend and PostgreSQL database.

## Architecture

The application consists of three main services managed by Docker Compose:

```text
                 Docker Compose
                       |
          +------------+------------+
          |            |            |
      Frontend      Backend     PostgreSQL
      Next.js       Express       Database
      :3000         :3333         :5432
          |            |            |
          +------------+------------+
                Docker Network
                       |
                 Persistent Volume
```

### Services

| Service | Technology | Description |
|---|---|---|
| Frontend | Next.js | User interface and web application |
| Backend | Node.js / Express.js | REST API and application logic |
| Database | PostgreSQL | Persistent application data |

## Technologies

- **Docker** – Application containerization.
- **Docker Compose** – Multi-container application orchestration.
- **Node.js / Express.js** – Backend runtime and API.
- **Next.js / React** – Frontend application.
- **PostgreSQL** – Relational database.
- **Docker Volumes** – Persistent database storage.
- **Docker Networks** – Communication between application services.
- **Prometheus** – Application metrics endpoint integration.

## Project Structure

```text
scootarea-infrastructure/
│
├── docker-compose.yml
├── .env.example
├── .gitignore
│
├── frontend/
│   └── Dockerfile
│
├── backend/
│   └── Dockerfile
│
└── README.md
```

*Adjust the structure above to match the actual locations of your Dockerfiles and configuration files.*

## Prerequisites

Before running the application, install:

- Docker Desktop (Windows/macOS) or Docker Engine (Linux).
- Docker Compose v2.
- Git.

Verify your installation:

```bash
docker --version
docker compose version
```

## Environment Configuration

Create an environment file based on the provided example:

```bash
cp .env.example .env
```

Configure the required environment variables before starting the application.

Do not commit `.env` files containing credentials, passwords, database connection strings or other secrets.

## Running the Application

Clone the repository:

```bash
git clone <repository-url>
cd scootarea-infrastructure
```

Build the images and start the containers:

```bash
docker compose up -d --build
```

Check running services:

```bash
docker compose ps
```

## Container Management

View resource consumption:

```bash
docker stats
```

View application logs:

```bash
docker compose logs -f
```

View logs for a specific service:

```bash
docker compose logs -f backend
```

Execute commands inside a running container:

```bash
docker compose exec backend sh
```

Restart a service:

```bash
docker compose restart backend
```

Stop the application:

```bash
docker compose down
```

To stop the application and remove its associated volumes:

```bash
docker compose down -v
```

**Warning:** Removing volumes may permanently delete PostgreSQL data.

## Networking and Storage

### Docker Networking

Docker Compose creates a dedicated network for communication between the application services.

Containers communicate with each other using their service names and internal container ports.

### Persistent Storage

PostgreSQL uses a Docker volume to preserve database data independently of the container lifecycle.

This allows database data to remain available when containers are recreated, provided the volume is not removed.

## Monitoring and Troubleshooting

Docker provides built-in tools for inspecting application health and resource consumption.

Useful commands:

```bash
# Container status
docker compose ps

# CPU and memory consumption
docker stats

# Container logs
docker compose logs -f

# Inspect a container
docker inspect <container-name>

# Execute a command inside a container
docker exec -it <container-name> sh
```

The backend also exposes a metrics endpoint for application monitoring, which can be integrated with Prometheus.

## Future Improvements

Planned infrastructure improvements:

- GitHub Actions CI/CD pipeline.
- Automated Docker image builds.
- Automated deployment to a Linux server.
- Prometheus and Grafana monitoring.
- Centralized logging with Graylog.
- Automated PostgreSQL backups.
- Reverse proxy configuration with Nginx.
- Infrastructure automation using Python and Bash.

## Author

**Luka Kharaishvili**

GitHub: https://github.com/lukakhara

ScootArea Portfolio: https://scoot-area-next-js.vercel.app
