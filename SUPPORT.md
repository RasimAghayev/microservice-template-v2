# Support

## Getting Help

### Documentation

- [README](README.md) - Project overview and quick start
- [Stack Templates](templates/) - Language-specific documentation
- [Architecture Docs](docs/architecture/) - ADRs and design decisions
- [API Documentation](docs/api/) - OpenAPI specifications
- [Runbooks](docs/runbooks/) - Operational procedures
- [CHANGELOG](CHANGELOG.md) - Release history

### Community Support

- **GitHub Discussions**: [Ask questions, share ideas](https://github.com/RasimAghayev/microservice-template-v2/discussions)
- **GitHub Issues**: [Bug reports and feature requests](https://github.com/RasimAghayev/microservice-template-v2/issues)
- **Stack Overflow**: Tag `microservice-template-v2`

### Direct Support

- **Email**: support@rasimaghayev.com
- **Response Time**: 2-3 business days

## Commercial Support

For enterprise support, SLA guarantees, and custom template development:

- **Email**: enterprise@rasimaghayev.com
- **Services**: Custom stack development, migration assistance, architecture review, training workshops

## Contributing to Support

Help improve support by:

- Improving template documentation
- Answering questions in Discussions
- Triaging issues
- Writing tutorials and guides for specific stacks
- Reporting bugs in generated projects

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## FAQ

### General Questions

**Q: What is this template for?**
A: Rapid initialization of production-ready microservices in multiple languages/frameworks.

**Q: Which stacks are supported?**
A: Go (Gin/gRPC), Java (Spring Boot 3), Python (FastAPI), Node.js (Fastify), Rust (Axum).

**Q: How do I use this template?**
A: Click "Use this template" on GitHub, select your stack, and follow the stack-specific README.

**Q: Can I add my own stack?**
A: Yes! See [CONTRIBUTING.md#adding-a-new-stack](CONTRIBUTING.md#adding-a-new-stack).

**Q: Is this production-ready?**
A: Yes, each stack includes production-grade configurations, observability, security, and CI/CD.

### Template Usage

**Q: How do I customize a generated project?**
A: Modify the generated files directly. The template is a starting point, not a framework.

**Q: How do I update a generated project with template improvements?**
A: This is a copy-paste template, not a dependency. Manually apply improvements or re-generate.

**Q: Can I use just the Kubernetes/Helm parts?**
A: Yes, the `kubernetes/` and `docker/` directories are standalone.

**Q: How do I configure for my cloud provider?**
A: Use Kubernetes overlays (`kubernetes/overlays/`) and Helm values files.

### Troubleshooting

**Template generation fails**
- Ensure you have all prerequisites installed
- Check stack-specific requirements in `templates/<stack>/README.md`
- Run `make template-validate` to check template syntax

**Generated project doesn't build**
- Verify Docker is running
- Check stack-specific build instructions
- Ensure all dependencies are available

**CI pipeline fails**
- Check GitHub Actions logs
- Verify secrets are configured
- Ensure Docker registry access

**Kubernetes deployment fails**
- Verify kubectl context
- Check namespace exists
- Validate Helm values

## Release Information

- **Release Cycle**: Quarterly (aligned with LTS releases)
- **Versioning**: [Semantic Versioning](https://semver.org/)
- **Announcements**: GitHub Releases, Discussions
- **Migration Guides**: Provided for breaking changes

## Stack-Specific Support

| Stack | Documentation | Issues |
|-------|---------------|--------|
| Go | [templates/go-microservice/README.md](templates/go-microservice/README.md) | [Go Issues](https://github.com/RasimAghayev/microservice-template-v2/issues?q=label%3Ago) |
| Java | [templates/java-microservice/README.md](templates/java-microservice/README.md) | [Java Issues](https://github.com/RasimAghayev/microservice-template-v2/issues?q=label%3Ajava) |
| Python | [templates/python-microservice/README.md](templates/python-microservice/README.md) | [Python Issues](https://github.com/RasimAghayev/microservice-template-v2/issues?q=label%3Apython) |
| Node.js | [templates/node-microservice/README.md](templates/node-microservice/README.md) | [Node Issues](https://github.com/RasimAghayev/microservice-template-v2/issues?q=label%3Anode) |
| Rust | [templates/rust-microservice/README.md](templates/rust-microservice/README.md) | [Rust Issues](https://github.com/RasimAghayev/microservice-template-v2/issues?q=label%3Arust) |

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.