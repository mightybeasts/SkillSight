# Contributing to SkillSight

Thank you for your interest in SkillSight, an explainable AI resume analysis and job-matching platform with a mobile app for job seekers and a web dashboard for recruiters.

## Before you start

- Read the [README](README.md) for an overview of the project and its architecture.
- Follow [SETUP.md](SETUP.md) for local development setup. Never commit a real `.env` file or any API key, token, password or other credential; use `.env.example` as the template.
- For security issues, follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

## Making changes

1. Fork the repository and create a branch from `main` with a descriptive name, for example `fix/resume-parsing` or `feat/learning-paths`.
2. Keep changes focused and consistent with the existing structure: `apps/web` (Next.js recruiter dashboard), `apps/mobile` (Expo app), `services/api` (FastAPI service) and `packages/types`.
3. Run the relevant checks for the area you changed (for example the lint and typecheck scripts defined in the workspace `package.json` files) and make sure existing behaviour still works.
4. Use clear commit messages, for example `fix(api): handle empty resume text` or `docs: clarify setup steps`.

## Pull requests

- Describe what changed, why, and how you tested it.
- Link any related issue.
- Include screenshots for visible UI changes where helpful, without including personal data.
- Keep pull requests small enough to review; split unrelated changes into separate pull requests.

## Reporting bugs and suggesting features

Open an issue with steps to reproduce, expected and actual behaviour, and your environment (operating system, browser or device, and the app area affected). Please do not include personal data, resumes, or credentials in issues.

## Licence

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
