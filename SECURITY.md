# Security Policy

## Supported Versions

Currently, only the following versions of CIBug are supported with security updates:

| Version | Supported          |
| ------- | ------------------ |
| v1.0.x  | ✅ Supported (MVP) |
| < 1.0.x | ❌ Not Supported   |

## Security Overview

CIBug is designed as an internal tool (self-hosted). While we prioritize security, the MVP focuses on core functionality. Users should be aware of the following security aspects:

### 1. Data Privacy
- **Code Access**: CIBug requires read-only access to your repositories.
- **AI Privacy**: If using the AI Explainer (GLM-4), only the code findings and relevant context are sent to ZhipuAI. No full source code is uploaded.
- **Local Storage**: All scan results and artifacts are stored on your local filesystem/Docker volumes.

### 2. Secret Protection (Redaction)
CIBug includes a regex-based redaction layer to prevent sensitive information (API Keys, Passwords) from appearing in scan reports and AI prompts. 
> [!WARNING]
> While active, regex redaction is not exhaustive. Avoid committing secrets even in PRs.

### 3. Authentication & Authorization
- **API Access**: In the current MVP, API endpoints are intended for internal network use. Basic API Token authentication is supported via the `X-API-Token` header for certain endpoints.
- **Webhooks**: Gitea webhooks currently do not enforce signature verification. It is recommended to run CIBug within a private network or behind a reverse proxy that restricts IP ranges.

### 4. Running Environment
- CIBug runs in Docker/Colima. 
- Ensure your `docker-compose.yml` and `.env` files (containing `ZHIPUAI_API_KEY`) are excluded from version control.

## Reporting a Vulnerability

We take security seriously. If you find a vulnerability, please do NOT create a public issue. Instead, follow these steps:

1. Send an email to [security@example.com] (Placeholder - Replace with actual contact).
2. Provide a detailed description of the vulnerability and steps to reproduce.
3. We will acknowledge your report within 48 hours and provide a timeline for a fix.

## Security Roadmap (Planned)
- [ ] Gitea Webhook Secret (HMAC-SHA256) Verification.
- [ ] Comprehensive Secret Redaction Engine.
- [ ] Fine-grained RBAC for API access.
- [ ] Automated dependency vulnerability scanning for CIBug itself.
