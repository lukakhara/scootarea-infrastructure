# ScootArea Infrastructure

Docker-based infrastructure for deploying and running the ScootArea full-stack web application.

This repository contains the Docker configuration and deployment setup for running ScootArea using Docker Compose. It provides a multi-container environment for the frontend, backend, and PostgreSQL database.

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
- **Prometheus Metrics** – Backend application metrics endpoint.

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

## Prerequisites

Before running the application, install:

- Docker Desktop (Windows/macOS) or Docker Engine (Linux).
- Docker Compose v2.
- Git.

## Environment Configuration

Create an environment file based on the provided example:

```text
.env.example → .env
```

Configure the required environment variables before starting the application.

Do not commit `.env` files containing credentials, passwords, database connection strings, or other secrets.

## Running the Application

Clone the repository:

```text
git clone <repository-url>
cd scootarea-infrastructure
```

Build the images and start the containers:

```text
docker compose up -d --build
```

Check running services:

```text
docker compose ps
```

## Container Management

View resource consumption:

```text
docker stats
```

View application logs:

```text
docker compose logs -f
```

View logs for a specific service:

```text
docker compose logs -f backend
```

Execute commands inside a running container:

```text
docker compose exec backend sh
```

Restart a service:

```text
docker compose restart backend
```

Stop the application:

```text
docker compose down
```

To stop the application and remove its associated volumes:

```text
docker compose down -v
```

**Warning:** Removing volumes may permanently delete PostgreSQL data.

## Networking and Storage

### Docker Networking

Docker Compose creates a dedicated network for communication between application services.

Containers communicate with each other using their service names and internal container ports.

### Persistent Storage

PostgreSQL uses a Docker volume to preserve database data independently of the container lifecycle.

Database data remains available when containers are recreated, provided the associated volume is not removed.

## Monitoring and Troubleshooting

Docker provides built-in tools for inspecting application status and resource consumption.

The project uses Docker CLI commands to inspect containers, monitor resource usage, and troubleshoot application issues.

The backend also exposes a metrics endpoint for application monitoring.

## Future Improvements

- GitHub Actions CI/CD pipeline.
- Automated Docker image builds.
- Automated deployment to a Linux server.
- Prometheus and Grafana monitoring.
- Automated PostgreSQL backups.

## Author

**Luka Kharaishvili**

GitHub: https://github.com/lukakhara

ScootArea Portfolio: https://scoot-area-next-js.vercel.app
