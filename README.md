# Microservice Template v2

A production-ready microservice template for rapid project initialization. This template provides a solid foundation for building scalable, maintainable microservices with industry best practices.

## Features

- **Multi-language Support**: Templates for Go, Java, Python, Node.js, and more
- **Cloud-Native Ready**: Docker, Kubernetes, and Helm configurations
- **Observability Built-in**: Logging, metrics, tracing, and health checks
- **Security First**: Authentication, authorization, and security headers
- **CI/CD Pipeline**: GitHub Actions with test, build, and deploy stages
- **Documentation**: OpenAPI/Swagger, ADRs, and runbooks
- **Testing Strategy**: Unit, integration, contract, and load testing
- **Developer Experience**: Makefile, dev containers, and local tooling

## Quick Start

### Using as a Template

1. Click **"Use this template"** on GitHub
2. Choose your target stack:
   - `go-microservice` - Go with Gin/gRPC
   - `java-microservice` - Java 21 with Spring Boot 3
   - `python-microservice` - Python 3.11 with FastAPI
   - `node-microservice` - Node.js 20 with Fastify
   - `rust-microservice` - Rust with Axum
3. Clone your new repository
4. Follow stack-specific README

### Local Development

```bash
# Clone the template
git clone https://github.com/RasimAghayev/microservice-template-v2.git my-service
cd my-service

# Choose your stack (example: Go)
cp -r templates/go-microservice/* .

# Install dependencies
make deps

# Run locally
make run

# Run tests
make test
```

## Project Structure

```
microservice-template-v2/
├── .github/
│   ├── workflows/          # CI/CD pipelines
│   ├── ISSUE_TEMPLATE/     # Issue templates
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml      # Dependency updates
├── templates/
│   ├── go-microservice/    # Go template
│   ├── java-microservice/  # Java/Spring Boot template
│   ├── python-microservice/# Python/FastAPI template
│   ├── node-microservice/  # Node.js/Fastify template
│   └── rust-microservice/  # Rust/Axum template
├── kubernetes/             # K8s manifests (base + overlays)
├── docker/                 # Dockerfiles and compose
├── docs/
│   ├── architecture/       # ADRs and diagrams
│   ├── api/                # OpenAPI specs
│   └── runbooks/           # Operational procedures
├── Makefile                # Common development tasks
├── .devcontainer/          # VS Code dev container
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── SECURITY.md
├── SUPPORT.md
├── CHANGELOG.md
├── ACCESSIBILITY.md
└── CODEOWNERS
```

## Available Stacks

| Stack | Language | Framework | Status |
|-------|----------|-----------|--------|
| Go | Go 1.22+ | Gin, gRPC | ✅ Stable |
| Java | Java 21 | Spring Boot 3 | ✅ Stable |
| Python | Python 3.11+ | FastAPI | ✅ Stable |
| Node.js | Node.js 20+ | Fastify | ✅ Stable |
| Rust | Rust 1.75+ | Axum | 🚧 Beta |

Each stack includes:
- Project structure with clean architecture
- Configuration management (Viper, Spring Config, Pydantic, etc.)
- Database integration (PostgreSQL, MongoDB, Redis)
- Messaging (Kafka, RabbitMQ, NATS)
- Authentication (JWT, OAuth2, OIDC)
- Observability (OpenTelemetry, Prometheus, Grafana)
- Testing (unit, integration, contract, e2e)
- CI/CD (GitHub Actions, GitLab CI)
- Documentation (OpenAPI, ADRs, runbooks)

## Development Workflow

### Prerequisites

- Docker & Docker Compose
- Make
- Stack-specific tools (Go, Java, Python, Node.js, Rust)
- kubectl (for Kubernetes deployment)
- helm (for Helm charts)

### Common Commands

```bash
# Show all available commands
make help

# Install dependencies for all stacks
make deps-all

# Run tests for all stacks
make test-all

# Build Docker images for all stacks
make docker-build-all

# Lint all stacks
make lint-all

# Security scan
make security-scan

# Generate documentation
make docs
```

## CI/CD Pipeline

The template includes a comprehensive GitHub Actions workflow:

1. **Validate** - Lint, format, security scan
2. **Test** - Unit, integration, contract tests
3. **Build** - Multi-arch Docker images
4. **Scan** - Vulnerability scanning (Trivy, Grype)
5. **Deploy** - Staging and production deployments
6. **Release** - Automated semantic versioning

### Branch Strategy

- `main` - Protected, production-ready
- `develop` - Integration branch
- `feature/*` - Feature branches
- `release/*` - Release preparation
- `hotfix/*` - Emergency fixes

## Configuration

### Environment Variables

Each stack uses a consistent configuration pattern:

```bash
# Application
SERVICE_NAME=my-service
ENVIRONMENT=development
LOG_LEVEL=debug

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/db
DATABASE_POOL_SIZE=10

# Messaging
KAFKA_BROKERS=localhost:9092
RABBITMQ_URL=amqp://guest:guest@localhost:5672

# Observability
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
PROMETHEUS_PORT=9090

# Security
JWT_SECRET=your-secret-key
OAUTH2_ISSUER=https://auth.example.com
```

### Configuration Files

- `.env.example` - Example environment variables
- `config/` - Stack-specific configuration
- `kubernetes/overlays/` - Environment-specific K8s configs

## Deployment

### Docker Compose (Local)

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### Kubernetes

```bash
# Deploy to development
kubectl apply -k kubernetes/overlays/dev

# Deploy to production
kubectl apply -k kubernetes/overlays/prod

# Check status
kubectl get pods -n my-service
```

### Helm

```bash
# Install chart
helm install my-service ./kubernetes/helm/my-service \
  --namespace my-service \
  --create-namespace \
  --values ./kubernetes/helm/my-service/values-dev.yaml

# Upgrade
helm upgrade my-service ./kubernetes/helm/my-service \
  --namespace my-service \
  --values ./kubernetes/helm/my-service/values-prod.yaml
```

## Observability

### Metrics

- Prometheus metrics at `/metrics`
- Custom business metrics
- RED metrics (Rate, Errors, Duration)
- USE metrics (Utilization, Saturation, Errors)

### Logging

- Structured JSON logging
- Correlation IDs for request tracing
- Log levels: debug, info, warn, error
- Centralized logging (ELK/Loki)

### Tracing

- OpenTelemetry instrumentation
- Distributed tracing with Jaeger/Tempo
- W3C Trace Context propagation
- Custom spans for business operations

### Health Checks

- Liveness probe at `/health/live`
- Readiness probe at `/health/ready`
- Startup probe at `/health/startup`
- Dependency health checks

## Security

- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI
- Dependency scanning (Dependabot, Trivy)
- SBOM generation (Syft)
- Policy enforcement (OPA/Gatekeeper)

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## Testing

```bash
# Unit tests
make test-unit

# Integration tests
make test-integration

# Contract tests (Pact)
make test-contract

# End-to-end tests
make test-e2e

# Load tests (k6)
make test-load

# All tests
make test-all
```

## Documentation

- **API**: OpenAPI 3.0 specs in `docs/api/`
- **Architecture**: ADRs in `docs/architecture/`
- **Operations**: Runbooks in `docs/runbooks/`
- **Developer Guide**: `docs/developer-guide.md`

Generate docs:
```bash
make docs
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE).

## Support

See [SUPPORT.md](SUPPORT.md) for support options.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.