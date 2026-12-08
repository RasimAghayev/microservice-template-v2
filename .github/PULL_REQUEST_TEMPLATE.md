## Description

Brief description of changes and motivation.

Fixes #(issue number)

## Type of Change

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Refactoring (no functional changes)
- [ ] Performance improvement
- [ ] Security enhancement
- [ ] Test coverage improvement
- [ ] Dependency update
- [ ] New stack addition
- [ ] Template improvement

## Affected Stack(s)

- [ ] Core template
- [ ] Go (Gin/gRPC)
- [ ] Java (Spring Boot 3)
- [ ] Python (FastAPI)
- [ ] Node.js (Fastify)
- [ ] Rust (Axum)
- [ ] Kubernetes/Helm
- [ ] Docker
- [ ] CI/CD
- [ ] Documentation

## Testing

### Test Coverage

- [ ] Template validation passes (`make template-validate`)
- [ ] Generated project builds (`make template-test-build`)
- [ ] Unit tests added/updated for affected stack(s)
- [ ] Integration tests added/updated
- [ ] Manual testing performed

### Test Results

```bash
# Paste relevant test output here
make test-all
```

### Test Scenarios

- [ ] Template renders correctly
- [ ] Generated project compiles/builds
- [ ] Generated project tests pass
- [ ] Docker image builds
- [ ] Kubernetes manifests validate
- [ ] Helm chart lints
- [ ] CI workflow runs successfully

## Checklist

### Code Quality

- [ ] Code follows project style guidelines for affected stack(s)
- [ ] No new linter warnings
- [ ] Code is self-documenting with clear naming
- [ ] Complex logic has comments
- [ ] No commented-out code
- [ ] Template variables use consistent `{{PLACEHOLDER}}` syntax

### Documentation

- [ ] Root README updated (if needed)
- [ ] Stack README updated (if needed)
- [ ] CONTRIBUTING.md updated (if process changed)
- [ ] CHANGELOG.md updated (Unreleased section)
- [ ] Configuration changes documented
- [ ] Migration guide (if breaking changes)
- [ ] Architecture Decision Record (for significant changes)

### Security

- [ ] No secrets or credentials in template
- [ ] Generated projects use secure defaults
- [ ] Security scanning considerations addressed
- [ ] Dependencies pinned with hashes where possible
- [ ] Non-root containers maintained

### Template Quality

- [ ] All placeholder variables documented
- [ ] Sensible defaults provided
- [ ] `.env.example` files updated
- [ ] Generated project structure consistent
- [ ] Cross-stack consistency maintained

### Deployment

- [ ] Kubernetes manifests updated (if needed)
- [ ] Helm chart updated (if needed)
- [ ] Dockerfiles updated (if needed)
- [ ] CI/CD workflows updated (if needed)
- [ ] Backward compatibility maintained
- [ ] Rollback plan considered

## Screenshots / Recordings

If applicable, add screenshots or recordings demonstrating the changes.

## Additional Notes

Any additional information, concerns, or context for reviewers.

---

### For Reviewers

- [ ] Template validation passes
- [ ] Generated project test build passes
- [ ] All CI checks pass
- [ ] Security scan passes
- [ ] Documentation accurate
- [ ] No merge conflicts
- [ ] Cross-stack impact assessed