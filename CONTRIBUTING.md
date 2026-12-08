# Contributing to Microservice Template v2

Thank you for your interest in contributing! This template aims to be the best starting point for microservice projects.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Adding a New Stack](#adding-a-new-stack)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Documentation](#documentation)
- [Pull Request Process](#pull-request-process)
- [Issue Reporting](#issue-reporting)
- [Security Issues](#security-issues)

## Code of Conduct

This project adheres to the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to security@rasimaghayev.com.

## Getting Started

### Prerequisites

- Git
- Make
- Docker & Docker Compose
- At least one stack toolchain (Go, Java, Python, Node.js, Rust)
- kubectl, helm (for Kubernetes work)

### Setting Up Development Environment

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/microservice-template-v2.git
   cd microservice-template-v2
   ```
3. Add upstream remote:
   ```bash
   git remote add upstream https://github.com/RasimAghayev/microservice-template-v2.git
   ```
4. Verify setup:
   ```bash
   make help
   ```

## Development Workflow

### Branch Naming Convention

- Stack addition: `stack/<language>-<framework>`
- Feature: `feature/description`
- Bug fix: `fix/description`
- Documentation: `docs/description`
- Template improvement: `template/description`
- CI/CD: `ci/description`

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`, `template`

Scopes: `go`, `java`, `python`, `node`, `rust`, `k8s`, `docker`, `ci`, `docs`, `core`

Examples:
```
feat(go): add gRPC gateway support
fix(java): resolve Spring Boot 3.2 compatibility
template(python): add FastAPI async lifespan events
docs(k8s): update Helm chart documentation
ci(core): add Trivy security scanning
```

### Making Changes

1. Create a new branch from `main`:
   ```bash
   git checkout main
   git pull upstream main
   git checkout -b feat/your-feature-name
   ```

2. Make your changes following coding standards

3. Test your changes:
   ```bash
   # Test specific stack
   make test-go
   
   # Or test all
   make test-all
   ```

4. Run linting:
   ```bash
   make lint-all
   ```

5. Commit your changes:
   ```bash
   git add .
   git commit -m "feat(scope): your descriptive message"
   ```

6. Push to your fork:
   ```bash
   git push origin feat/your-feature-name
   ```

7. Create a Pull Request

## Adding a New Stack

To add a new language/framework stack:

1. **Create stack directory**:
   ```
   templates/<language>-microservice/
   ```

2. **Required structure**:
   ```
   templates/<language>-microservice/
   ├── README.md                 # Stack-specific docs
   ├── Dockerfile                # Multi-stage build
   ├── docker-compose.yml        # Local development
   ├── Makefile                  # Stack-specific commands
   ├── .github/workflows/        # CI/CD for this stack
   ├── src/                      # Source code
   ├── tests/                    # Test files
   ├── config/                   # Configuration examples
   ├── kubernetes/               # K8s manifests
   ├── helm/                     # Helm chart
   ├── docs/                     # Stack-specific docs
   └── .devcontainer/            # Dev container (optional)
   ```

3. **Required features**:
   - [ ] Health checks (liveness, readiness, startup)
   - [ ] Structured logging (JSON)
   - [ ] OpenTelemetry instrumentation
   - [ ] Prometheus metrics endpoint
   - [ ] Configuration via environment variables
   - [ ] Database integration example
   - [ ] Messaging integration example
   - [ ] Authentication (JWT/OAuth2)
   - [ ] Unit, integration, contract tests
   - [ ] OpenAPI/Swagger documentation
   - [ ] Docker multi-stage build
   - [ ] Kubernetes manifests with Kustomize
   - [ ] Helm chart
   - [ ] CI/CD workflow
   - [ ] Dependabot configuration
   - [ ] Security scanning
   - [ ] README with quick start

4. **Update root Makefile** to include new stack targets

5. **Update documentation** in `docs/` and root README

6. **Add CI workflow** for the new stack

7. **Test thoroughly** before submitting PR

## Coding Standards

### General Principles

- Follow each language's official style guide
- Use consistent project structure across stacks
- Prefer composition over inheritance
- Design for testability
- Document public APIs
- Handle errors explicitly

### Language-Specific

| Language | Style Guide | Linter | Formatter |
|----------|-------------|--------|-----------|
| Go | Effective Go | golangci-lint | gofmt |
| Java | Google Java Style | Checkstyle, SpotBugs | google-java-format |
| Python | PEP 8 | ruff, mypy | black, isort |
| Node.js | StandardJS | ESLint | Prettier |
| Rust | Rust API Guidelines | Clippy | rustfmt |

### Template Standards

- Use `{{PLACEHOLDER}}` syntax for template variables
- Provide sensible defaults
- Include `.env.example` files
- Document all configuration options
- Version template with semantic versioning

## Testing

### Test Categories

1. **Unit Tests** - Fast, isolated, no external dependencies
2. **Integration Tests** - Test interactions with databases, messaging
3. **Contract Tests** - Consumer-driven contracts (Pact)
4. **E2E Tests** - Full system tests
5. **Load Tests** - Performance benchmarks (k6)

### Running Tests

```bash
# All stacks
make test-all

# Specific stack
make test-go
make test-java
make test-python
make test-node
make test-rust

# Specific test type
make test-unit
make test-integration
make test-contract
make test-e2e
make test-load
```

### Coverage Targets

- Unit: ≥ 80%
- Integration: ≥ 60%
- Overall: ≥ 70%

## Documentation

### Required Documentation

Each stack must include:

- `README.md` - Quick start, configuration, API reference
- `docs/architecture/` - ADRs for key decisions
- `docs/api/openapi.yaml` - OpenAPI 3.0 spec
- `docs/runbooks/` - Operational procedures
- `CHANGELOG.md` - Stack-specific changelog

### Documentation Standards

- Use Markdown with consistent formatting
- Include code examples for all features
- Document all environment variables
- Provide troubleshooting guides
- Keep docs in sync with code

## Pull Request Process

### Before Submitting

- [ ] All tests pass (`make test-all`)
- [ ] Linting passes (`make lint-all`)
- [ ] Security scan passes (`make security-scan`)
- [ ] Documentation updated
- [ ] CHANGELOG.md updated (Unreleased section)
- [ ] Conventional commit messages
- [ ] Template variables work correctly

### PR Requirements

1. **Title**: Follow conventional commits format
2. **Description**: Clear description of changes and motivation
3. **Stack Affected**: List affected stacks
4. **Breaking Changes**: Clearly marked
5. **Migration Guide**: Required for breaking changes
6. **Screenshots**: For UI/CLI changes

### Review Process

1. Automated checks must pass (CI)
2. At least 1 approval from maintainers
3. All conversations resolved
4. Branch up to date with `main`
5. Template validation passes

### Template Validation

PRs modifying templates must pass:
```bash
# Validate template renders correctly
make template-validate

# Test generated project builds
make template-test-build
```

## Issue Reporting

### Bug Reports

Use the [Bug Report Template](.github/ISSUE_TEMPLATE/bug.md).

### Feature Requests

Use the [Feature Request Template](.github/ISSUE_TEMPLATE/feature.md).

### Stack Requests

For new stack requests, use the feature template and include:
- Language and framework justification
- Target audience
- Maintenance commitment
- Example use cases

### Documentation Issues

Use the [Documentation Template](.github/ISSUE_TEMPLATE/docs.md).

## Security Issues

**Do not create public issues for security vulnerabilities.**

Report security issues privately to: **security@rasimaghayev.com**

See [SECURITY.md](SECURITY.md) for our full security policy.

## Recognition

Contributors recognized in:
- CONTRIBUTORS.md (auto-generated)
- Release notes
- Template README credits

## Questions?

- Open a [Discussion](https://github.com/RasimAghayev/microservice-template-v2/discussions)
- Check existing [Issues](https://github.com/RasimAghayev/microservice-template-v2/issues)
- Email: dev@rasimaghayev.com