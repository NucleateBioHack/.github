# Security Policy

## Supported Versions

This section describes which versions of projects in the NucleateBioHack organization are currently being supported with security updates.

| Version | Supported          |
| ------- | ------------------ |
| Latest  | :white_check_mark: |
| Older   | :x:                |

For Nucleate BioHack 2025 projects, we primarily support the latest version. If you're using an older version, please update to the latest release.

## Reporting a Vulnerability

We take the security of our projects seriously. If you discover a security vulnerability, please follow these steps:

### Do Not

- **Do not** open a public GitHub issue for security vulnerabilities
- **Do not** disclose the vulnerability publicly until it has been addressed
- **Do not** exploit the vulnerability beyond what is necessary to demonstrate it

### Do

1. **Report privately**: Use GitHub's private security advisory feature or contact the maintainers directly
2. **Provide details**: Include a clear description of the vulnerability, including:
   - Type of vulnerability
   - Full paths or locations of affected source code
   - Step-by-step instructions to reproduce the issue
   - Proof-of-concept or exploit code (if possible)
   - Impact of the vulnerability
   - Suggested fix (if you have one)

### Response Timeline

- **Initial Response**: We aim to acknowledge receipt within 48 hours
- **Status Updates**: We'll provide updates on our progress at least every 7 days
- **Resolution**: We'll work to address critical vulnerabilities as quickly as possible, typically within 30 days

### What to Expect

1. **Acknowledgment**: We'll confirm receipt of your report
2. **Investigation**: We'll investigate and validate the vulnerability
3. **Resolution**: We'll develop and test a fix
4. **Disclosure**: After the fix is deployed, we'll coordinate public disclosure
5. **Credit**: We'll acknowledge your contribution (if you wish)

## Security Best Practices for Contributors

When contributing to Nucleate BioHack 2025 projects:

### Code Security

- **Never commit secrets**: Don't include API keys, passwords, or tokens in code
- **Validate input**: Always validate and sanitize user input
- **Use dependencies wisely**: Keep dependencies up-to-date and review their security
- **Follow secure coding practices**: Use parameterized queries, avoid eval(), etc.

### Data Security

- **Protect sensitive data**: Be especially careful with biological data, patient information, or proprietary research
- **Use encryption**: Encrypt sensitive data at rest and in transit
- **Minimize data exposure**: Only collect and store necessary data
- **Comply with regulations**: Follow HIPAA, GDPR, and other relevant regulations

### Bioinformatics-Specific Considerations

- **Validate biological data**: Ensure sequence files, protein structures, and datasets are from trusted sources
- **Secure computational resources**: Protect cloud computing credentials and resources
- **Document data provenance**: Track where data comes from and how it's processed
- **Consider ethical implications**: Be mindful of dual-use research concerns

## Security Tools

We encourage the use of security tools in development:

- **Dependency scanning**: Tools like Dependabot, Snyk
- **Static analysis**: Tools like CodeQL, Bandit (Python), ESLint security plugins
- **Secret scanning**: GitHub's secret scanning, git-secrets
- **Container scanning**: For Docker images and containerized applications

## Scope

This security policy applies to:

- All repositories under the NucleateBioHack organization
- Code, documentation, and infrastructure configurations
- Dependencies and third-party integrations
- Data handling and processing pipelines

## Exclusions

The following are generally out of scope:

- Vulnerabilities in third-party services we don't control
- Issues requiring unlikely user interaction or social engineering
- Theoretical vulnerabilities without practical exploit
- Issues in deprecated or unsupported versions

## Recognition

We appreciate security researchers who help keep our projects safe:

- Security contributors will be credited in security advisories (with permission)
- Significant findings may be recognized in project documentation
- We'll coordinate disclosure timing to give you credit for your discovery

## Questions?

If you have questions about this security policy or need clarification, please open a discussion or contact the maintainers.

---

Thank you for helping keep Nucleate BioHack 2025 and our community safe! 🔒🧬
