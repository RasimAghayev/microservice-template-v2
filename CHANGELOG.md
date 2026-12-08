# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial template structure with multi-stack support
- Community health files (CODE_OF_CONDUCT, CONTRIBUTING, SECURITY, SUPPORT)
- Generic CI workflow with validation
- Comprehensive README with stack overview

### Changed
- Enhanced documentation structure

### Security
- Added SECURITY.md with vulnerability reporting process

## [2.0.0] - 2024-01-15

### Added
- Go microservice template (Gin, gRPC, Wire)
- Java microservice template (Spring Boot 3, Maven/Gradle)
- Python microservice template (FastAPI, Pydantic, SQLAlchemy)
- Node.js microservice template (Fastify, TypeScript, Prisma)
- Rust microservice template (Axum, Tokio, SeaORM) - Beta
- Kubernetes manifests with Kustomize overlays
- Helm charts for all stacks
- Docker multi-stage builds
- GitHub Actions CI/CD pipelines
- Dependabot configuration
- OpenTelemetry instrumentation
- Prometheus metrics and Grafana dashboards
- OpenAPI 3.0 specifications
- Architecture Decision Records (ADRs)
- Operational runbooks
- Developer guide
- Dev container configurations
- Makefile with cross-stack commands
- Template validation and testing

### Security
- Non-root container users
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI (Trivy, Grype, Syft)
- SBOM generation
- OPA policy examples

### Changed
- Migrated from v1 single-stack to v2 multi-stack architecture
- Standardized project structure across all stacks
- Unified configuration management patterns
- Improved developer experience with Makefile targets

---

## Release Notes Template

### [Version] - YYYY-MM-DD

#### Added
- New features

#### Changed
- Changes in existing functionality

#### Deprecated
- Soon-to-be removed features

#### Removed
- Removed features

#### Fixed
- Bug fixes

#### Security
- Vulnerability fixes

#### Stack Updates
- Go: changes
- Java: changes
- Python: changes
- Node.js: changes
- Rust: changes