# Security Policy

## Supported Versions

We actively support the following template versions with security updates:

| Version | Supported          |
| ------- | ------------------ |
| 2.x.x   | :white_check_mark: |
| 1.x.x   | :x:                |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, please report them via email to: **security@rasimaghayev.com**

### What to Include

Please include the following information in your report:

- Type of issue (e.g., template injection, insecure default configuration, vulnerable dependency)
- Affected stack(s): Go, Java, Python, Node.js, Rust, or core template
- Full paths of source file(s) related to the manifestation of the issue
- The location of the affected source code (tag/branch/commit or direct URL)
- Any special configuration required to reproduce the issue
- Step-by-step instructions to reproduce the issue
- Proof-of-concept or exploit code (if possible)
- Impact of the issue, including how an attacker might exploit it
- Suggested fix or mitigation (if any)

### Response Timeline

- **Initial response**: Within 48 hours
- **Status update**: Within 5 business days
- **Fix timeline**: Depends on severity, typically within 30 days for critical issues

### Disclosure Policy

- We follow responsible disclosure practices
- We will coordinate with you on public disclosure timing
- Credit will be given for responsible disclosure (unless you prefer anonymity)
- Fixed versions will be released with security advisories

## Template Security Considerations

### Generated Projects

Projects generated from this template inherit security characteristics from:

- Base Docker images (use distroless/scratch where possible)
- Framework default configurations (secure by default)
- Dependency versions (pinned, regularly updated)
- Network policies (deny by default)
- Secret management (external secrets, not in code)

### Template Security Features

- Non-root container users
- Read-only root filesystem
- Dropped Linux capabilities
- Security scanning in CI (Trivy, Grype, Syft)
- Dependency scanning (Dependabot, OWASP Dependency Check)
- SBOM generation (Syft)
- Policy-as-code (OPA/Rego examples)
- Secure defaults for all configurations

### Known Security Considerations

- Template variables must be sanitized before use
- Generated secrets should be rotated immediately
- Default configurations are development-oriented; review for production
- Third-party templates may have different security postures
- Regular template updates required to pick up security fixes

## Security Best Practices for Template Users

### For Template Consumers

1. **Audit generated code** before deploying to production
2. **Update dependencies** immediately after project generation
3. **Review and customize** all security configurations
4. **Enable security scanning** in your CI/CD pipeline
5. **Monitor Dependabot alerts** for your generated project
6. **Use external secret management** (Vault, AWS Secrets Manager, etc.)
7. **Implement network policies** in Kubernetes
8. **Run regular penetration tests**

### For Template Maintainers

1. **Pin dependency versions** with known-good hashes
2. **Scan base images** weekly for vulnerabilities
3. **Test security features** in CI for each stack
4. **Update templates** within 7 days of critical CVEs
5. **Document security assumptions** clearly
6. **Provide migration guides** for security updates

## Third-Party Dependencies

We regularly scan template dependencies for vulnerabilities using:

- GitHub Dependabot (all stacks)
- OWASP Dependency Check (Java, Python)
- Trivy/Grype (container images)
- Syft (SBOM generation)
- Renovate/Dependabot (automated updates)

## Compliance

This template aims to help generated projects align with:

- OWASP Application Security Verification Standard (ASVS) Level 2
- NIST Cybersecurity Framework
- CIS Kubernetes Benchmarks
- SOC 2 Type II controls (for managed deployments)
- GDPR data protection principles

## Contact

For security-related questions or concerns:
- Email: security@rasimaghayev.com
- PGP Key: Available on request
- Security Advisories: GitHub Security Advisories tab