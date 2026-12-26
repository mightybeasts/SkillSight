# Security Policy

## Reporting a vulnerability

Please do not report security vulnerabilities through public GitHub issues, pull requests, or discussions.

Use GitHub's private vulnerability reporting for this repository: go to the **Security** tab and choose **Report a vulnerability**. Include a description of the issue, the affected area, steps to reproduce, and the potential impact. Please do not include real credentials, personal data, or other people's resumes in your report.

## Handling secrets

- Never commit a real `.env` file, API key, token, password, private key, or other credential to this repository.
- Use `.env.example` as the template for local configuration and keep real values only in your local environment or your deployment provider's secret store.
- If a credential is ever committed or otherwise exposed, treat it as compromised: revoke or rotate it immediately, then remove it from the repository. Deleting the file alone is not enough, because the value may remain in git history.

## Supported versions

Security fixes are applied to the latest code on the `main` branch.
