# Security Policy

## Our Commitment

Security and privacy are fundamental principles of Finance OSS. As a financial management application, we recognize the importance of protecting personal information, financial records, and shared financial data.

We appreciate the efforts of security researchers and community members who help improve the security of Finance OSS.

## Supported Versions

Finance OSS is currently under active development.

Security updates will primarily target the latest stable release once available. Support for previous versions will be evaluated on a case-by-case basis.

## Reporting a Vulnerability

If you discover a security vulnerability in Finance OSS, please report it privately through [GitHub Security Advisories](https://github.com/LucasNav6/finance-oss/security/advisories/new).

If private vulnerability reporting is unavailable, please open an issue requesting a private security contact without disclosing any technical details.

Please do not disclose security vulnerabilities through public issues, discussions, or pull requests.

## Required Information

To help us understand and address the vulnerability, please include:

- A clear and descriptive title.
- A detailed description of the vulnerability.
- The affected version or commit.
- Steps to reproduce the issue using synthetic data.
- The potential security impact.
- The affected components.
- Supporting evidence, if applicable.
- Suggested remediation, if available.

Please remove all sensitive information before submitting your report.

## Sensitive Information

Never include the following information in a vulnerability report:

- Passwords or authentication credentials.
- API keys or access tokens.
- Session cookies.
- Banking credentials.
- Credit or debit card information.
- Personal financial records.
- Production database dumps.
- Personally identifiable information.

## Vulnerability Classification

Reported vulnerabilities will be evaluated according to their severity, impact, and exploitability.

| Severity | Description |
|----------|-------------|
| Critical | Severe compromise of the application or widespread exposure of sensitive financial data. |
| High | Unauthorized access to accounts or significant exposure of sensitive information. |
| Medium | Limited security impact under specific conditions. |
| Low | Minor security weaknesses with limited practical impact. |
| Informational | Security recommendations and potential improvements. |

## Vulnerability Management

Our vulnerability management process consists of the following steps:

1. Receive and review the vulnerability report.
2. Validate and reproduce the reported issue.
3. Assess its severity and potential impact.
4. Develop and test a remediation.
5. Publish the security update.
6. Coordinate disclosure when appropriate.

## Responsible Disclosure

We kindly ask security researchers to:

- Conduct testing only on authorized environments.
- Use synthetic data whenever possible.
- Respect user privacy and data confidentiality.
- Avoid disrupting application availability.
- Avoid accessing or modifying third-party information.
- Allow reasonable time for remediation before public disclosure.

## Security Updates

Security updates and relevant advisories will be published through [GitHub Security Advisories](https://github.com/LucasNav6/finance-oss/security/advisories) and [GitHub Releases](https://github.com/LucasNav6/finance-oss/releases), when applicable.

## Self-Hosted Deployments

Users operating self-hosted instances are responsible for:

- Keeping their installations up to date.
- Maintaining secure infrastructure.
- Protecting credentials and environment variables.
- Configuring appropriate access controls.
- Maintaining secure and tested backups.
- Reviewing published security advisories.

## Acknowledgments

We appreciate responsible security disclosures and the contributions of everyone who helps make Finance OSS safer for its community.
