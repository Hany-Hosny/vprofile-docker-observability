# VProfile — Multi-Tier Containerization & Observability

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

## Project Overview

An end-to-end DevOps project focused on containerizing,
deploying, and monitoring a multi-tier Java web application
on a Rocky Linux environment.

This project represents the evolution of a traditional
virtual machine-based infrastructure into a containerized
architecture with integrated observability.

The implementation covers the complete workflow from
source code analysis and image building to deployment,
networking, persistent storage, troubleshooting,
monitoring, and controlled load testing.

## Project Highlights

| Component | Result |
|---|---|
| Running Containers | 9 |
| Custom Docker Images | 3 |
| Dedicated Bridge Networks | 3 |
| Persistent Named Volumes | 4 |
| Containers Verified Healthy | 7 |
| Active Prometheus Targets | 3 |
| Grafana Dashboards | 2 |

## Architecture

![Infrastructure Architecture](docs/architecture.png)

The infrastructure consists of two main stacks:

- Application Stack
- Monitoring and Observability Stack

### Application Traffic Flow

```mermaid
flowchart LR
    Client -->|HTTP :80| Nginx
    Nginx -->|HTTP :8080| Tomcat
    Tomcat -->|TCP :3306| MySQL
    Tomcat -->|TCP :11211| Memcached
    Tomcat -->|AMQP :5672| RabbitMQ
```

### Monitoring Flow

```mermaid
flowchart LR
    Host[Rocky Linux Host] --> NodeExporter
    Containers[Docker Containers] --> cAdvisor
    Prometheus -->|Scrape :9100| NodeExporter
    Prometheus -->|Scrape :8080| cAdvisor
    Prometheus -->|Self Monitoring| Prometheus
    Grafana -->|PromQL Queries| Prometheus
```

## Technology Stack

| Category | Technologies |
|---|---|
| Operating System | Rocky Linux |
| Containerization | Docker, Docker Compose |
| Application | Java 17, Apache Maven |
| Application Server | Apache Tomcat |
| Reverse Proxy | Nginx |
| Database | MySQL |
| Caching | Memcached |
| Message Broker | RabbitMQ |
| Metrics Collection | Prometheus |
| Host Monitoring | Node Exporter |
| Container Monitoring | cAdvisor |
| Visualization | Grafana |
| Performance Testing | stress-ng, Apache Benchmark |
| Version Control | Git, GitHub |

## Repository Structure

```text
vprofile-docker-observability/
├── docker/
│   ├── app/
│   │   └── Dockerfile
│   ├── db/
│   │   ├── Dockerfile
│   │   └── db_backup.sql
│   ├── web/
│   │   ├── Dockerfile
│   │   └── nginx.conf
│   └── prometheus/
│       └── prometheus.yml
├── docs/
│   ├── architecture.png
│   └── screenshots/
├── src/
├── pom.xml
├── compose.yaml
├── .env.example
├── .gitignore
└── README.md
```

## Docker Images

Three custom Docker images were built for the
application, database, and reverse proxy.

| Image | Purpose |
|---|---|
| vprofile-app:1.0.0 | Java application running on Tomcat |
| vprofile-db:1.0.0 | MySQL with database initialization |
| vprofile-web:1.0.0 | Nginx with reverse proxy configuration |
| memcached:1.6-alpine | In-memory caching |
| rabbitmq:4-management | Message broker |
| prom/prometheus:v3.13.5 | Metrics collection and storage |
| prom/node-exporter:latest | Host metrics |
| gcr.io/cadvisor/cadvisor:latest | Container metrics |
| grafana/grafana:latest | Monitoring dashboards |

### Multi-Stage Application Build

The application image uses a multi-stage Docker build:

1. Maven build environment with Java 17.
2. Dependency resolution and application compilation.
3. WAR artifact generation.
4. Artifact deployment into the Tomcat runtime image.

This separates build-time dependencies from the
runtime environment and avoids including Maven
and unnecessary build tools in the final image.

## Network Architecture

Three user-defined Docker bridge networks were
implemented to segment application and monitoring traffic.

| Network | Connected Services |
|---|---|
| frontend-net | Nginx, Tomcat |
| backend-net | Tomcat, MySQL, Memcached, RabbitMQ |
| monitoring-net | Prometheus, Grafana, cAdvisor |

Node Exporter uses host networking and the host PID
namespace to support host-level metrics collection.

Docker's internal DNS provides service discovery,
allowing containers to communicate using service names
instead of hardcoded container IP addresses.

### Port Management

| Service | Host Port | Internal Port |
|---|---|---|
| Nginx | 80 | 80 |
| Tomcat | Not published | 8080 |
| MySQL | Not published | 3306 |
| Memcached | Not published | 11211 |
| RabbitMQ | Not published | 5672 |
| Prometheus | 127.0.0.1:9091 | 9090 |
| Grafana | 127.0.0.1:3000 | 3000 |
| Node Exporter | Docker bridge IP:9100 | Host networking |
| cAdvisor | Not published | 8080 |

Nginx acts as the external entry point for the application.

Prometheus and Grafana are bound to the host loopback
interface and accessed remotely through SSH tunneling.

## Persistent Storage

Docker named volumes are used to preserve application
and monitoring data across container recreation.

| Volume | Container Path |
|---|---|
| db-data | /var/lib/mysql |
| rabbitmq-data | /var/lib/rabbitmq |
| prometheus-data | /prometheus |
| grafana-data | /var/lib/grafana |

Bind mounts are also used to provide Prometheus
configuration and host-level information to the
monitoring components.

## Service Health Checks

Health checks and startup dependencies were configured
to improve deployment reliability.

| Service | Health Check |
|---|---|
| MySQL | Database connection and SQL query |
| Memcached | Protocol-level version request |
| RabbitMQ | TCP listener connectivity |
| Tomcat | HTTP application endpoint |
| Nginx | HTTP request through the reverse proxy |
| Prometheus | Readiness endpoint |
| cAdvisor | Image-provided health check |

The application startup sequence is controlled using
Docker Compose dependencies.

```mermaid
flowchart TD
    MySQL --> Ready{Backend Services Healthy}
    Memcached --> Ready
    RabbitMQ --> Ready
    Ready --> Tomcat
    Tomcat -->|Healthy| Nginx
```

Restart policies are configured using `unless-stopped`.

Health checks verify service readiness but do not
replace functional application testing or full
runtime orchestration.

## Monitoring & Observability

The monitoring stack provides visibility into host
and container resource utilization.

### Prometheus

Prometheus collects and stores time-series metrics
using a 15-second scrape interval.

Configured targets:

| Target | Endpoint |
|---|---|
| Prometheus | localhost:9090/metrics |
| Node Exporter | host.docker.internal:9100/metrics |
| cAdvisor | cadvisor:8080/metrics |

### Node Exporter

Collects host-level metrics, including:

- CPU utilization
- Memory and swap usage
- Disk utilization
- Filesystem capacity
- Network activity
- System load and uptime

### cAdvisor

Collects container-level resource metrics, including:

- Container CPU utilization
- Memory consumption
- Network traffic
- Filesystem and I/O statistics

### Grafana

Grafana is integrated with Prometheus using the
internal Docker service address:

```text
http://prometheus:9090
```

Two monitoring dashboards were configured:

| Dashboard | ID |
|---|---|
| Node Exporter Full | 1860 |
| cAdvisor Docker Insights | 19908 |

## Deployment Instructions

### Prerequisites

- Linux host with Docker installed
- Docker Compose
- Git
- Sufficient CPU, memory, and disk capacity
- SSH access for remote monitoring

### 1. Clone the Repository

```bash
git clone https://github.com/Hany-Hosny/vprofile-docker-observability.git

cd vprofile-docker-observability
```

### 2. Configure Environment Variables

```bash
cp .env.example .env
chmod 600 .env
```

Update the environment variables as required.

Database and RabbitMQ credentials must match
the application's configuration.

The example credentials are intended for
an isolated educational lab only.

### 3. Build Custom Images

```bash
docker build \
  -t vprofile-app:1.0.0 \
  -f docker/app/Dockerfile .

docker build \
  -t vprofile-db:1.0.0 \
  docker/db

docker build \
  -t vprofile-web:1.0.0 \
  docker/web
```

### 4. Verify Host Network Configuration

```bash
docker network inspect bridge \
  --format '{{range .IPAM.Config}}{{.Gateway}}{{end}}'
```

The current Node Exporter configuration uses
`172.17.0.1:9100`.

Adjust the listen address in compose.yaml if
the host uses a different Docker gateway.

### 5. Validate Configuration

```bash
docker compose config --quiet
```

Validate Prometheus configuration:

```bash
docker compose run --rm --no-deps \
  --entrypoint /bin/promtool prometheus \
  check config /etc/prometheus/prometheus.yml
```

### 6. Deploy the Infrastructure

```bash
docker compose up -d
```

### 7. Verify Deployment

```bash
docker compose ps
docker network ls
docker volume ls
```

### 8. Access the Application

```text
http://SERVER_IP
```

### 9. Access Monitoring Interfaces

Create an SSH tunnel from your local machine:

```bash
ssh -N \
  -L 9091:127.0.0.1:9091 \
  -L 3000:127.0.0.1:3000 \
  USER@SERVER_IP
```

Access the monitoring interfaces:

- Prometheus: http://localhost:9091
- Prometheus Targets: http://localhost:9091/targets
- Grafana: http://localhost:3000

Configure the Prometheus data source in Grafana
and import dashboards 1860 and 19908.

Grafana dashboard configuration was performed
manually in this implementation.

## Load Testing & Performance Validation

Controlled load testing was performed to validate
monitoring behavior and observe infrastructure
resource utilization under increased workloads.

### CPU Stress Test

```bash
stress-ng --cpu 2 \
  --timeout 180s \
  --metrics-brief
```

### Memory Stress Test

```bash
stress-ng --vm 1 \
  --vm-bytes 128M \
  --vm-keep \
  --timeout 120s \
  --metrics-brief
```

### HTTP Load Test

```bash
ab -t 180 -n 200000 \
  -c 10 -s 5 \
  http://127.0.0.1/
```

The tests generated measurable changes in CPU,
memory, and application container utilization.

Grafana dashboards were used to observe:

- Baseline resource utilization
- Resource consumption under load
- Recovery after load termination

These tests were conducted in a controlled
lab environment and do not represent
production capacity benchmarks.

## Challenges & Troubleshooting

### 1. Application Health Check Failure

**Problem:**

The original Tomcat health check returned:

```text
HTTP 405 Method Not Allowed
```

This prevented Nginx from starting because of
the configured service health dependency.

**Resolution:**

Application logs and HTTP endpoints were investigated.

The health check endpoint was changed from `/login`
to `/`, which returned HTTP 200.

**Outcome:**

Tomcat became healthy, allowing Nginx to start
successfully.

### 2. Prometheus Host Port Conflict

**Problem:**

Prometheus failed to bind to host port 9090 because
the port was already occupied by a systemd-managed socket.

**Resolution:**

The existing listener was identified using:

```bash
sudo ss -lntp 'sport = :9090'
```

The Prometheus host port was changed to 9091 while
preserving its internal container port of 9090.

**Outcome:**

Prometheus started successfully without disrupting
the existing host service.

### 3. Host-Level Metrics Collection

**Challenge:**

Node Exporter needed visibility into the actual
Linux host rather than only its container environment.

**Resolution:**

Host networking, host PID namespace, and a read-only
host filesystem mount were configured.

Prometheus communicates with Node Exporter using
the Docker host-gateway address.

### 4. Network Segmentation

**Challenge:**

Separate application components and monitoring services
required controlled communication.

**Resolution:**

Dedicated frontend, backend, and monitoring networks
were implemented alongside Docker DNS-based service discovery.

Only the application's Nginx entry point was published
on all host interfaces.

## Screenshots

### Running Application

![VProfile Application](docs/screenshots/vprofile-app.png)

### Docker Infrastructure

![Docker Infrastructure](docs/screenshots/docker-infrastructure.png)

### Prometheus Targets

![Prometheus Targets](docs/screenshots/prometheus-targets.png)

### Host Monitoring

![Node Exporter Dashboard](docs/screenshots/host-monitoring.png)

### Container Monitoring

![cAdvisor Dashboard](docs/screenshots/container-monitoring.png)

## Engineering Practices

- Multi-stage Docker builds
- Declarative container configuration
- Network segmentation
- Persistent storage management
- Service readiness checks
- Startup dependency management
- Internal service discovery
- Controlled port publishing
- Environment variable-based configuration
- Infrastructure and container observability
- Controlled load testing
- Linux-based troubleshooting
- Technical documentation

## Project Status

- [x] Application source code analysis
- [x] Custom Docker image creation
- [x] Multi-stage application build
- [x] Docker Compose deployment
- [x] Network segmentation
- [x] Persistent storage
- [x] Health checks and startup dependencies
- [x] Prometheus integration
- [x] Node Exporter integration
- [x] cAdvisor integration
- [x] Grafana dashboards
- [x] Controlled load testing

## Future Improvements

- Kubernetes orchestration
- CI/CD pipeline integration
- Application-specific metrics
- Alertmanager and notification integration
- Automated Grafana dashboard provisioning
- Image version pinning
- Production security hardening
- Resource limits and backup automation

## Project Scope

This project was implemented as an educational
DevOps lab and portfolio project.

Infrastructure and container monitoring are implemented.
Application-specific exporters, automated alerting,
and production-grade security hardening are outside
the current implementation scope.

cAdvisor uses privileged host access in this lab,
which should be reviewed before production deployment.

## Credits

Original VProfile application:

https://github.com/hkhcoder/vprofile-project

The containerization, Docker Compose architecture,
monitoring integration, troubleshooting, load testing,
and deployment documentation were implemented as
part of the Advanced DevOps Workshop at Senior Academy.

## Author

**Hany Hosny — DevOps Engineer**

- GitHub: https://github.com/Hany-Hosny
- LinkedIn: https://linkedin.com/in/hany-h0sny

---

**Build. Deploy. Monitor. Troubleshoot. Validate.**

Next milestone: Kubernetes Orchestration.

