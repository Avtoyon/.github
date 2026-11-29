# Development and release workflow

Apply the same branch convention to backend, frontend and homepage:

| Branch | Purpose |
| --- | --- |
| `main` | Production source; deploy only after successful checks |
| `feature/short-description` | One feature, merged through a pull request |
| `fix/short-description` | One fix, merged through a pull request |

No extra `prod` branch is needed. Add `dev` only alongside a separate staging
environment with its own database and secrets. Keep commits focused; coordinate
compatible backend and frontend changes across repositories.

Each component has its own GitHub Actions workflow, so a homepage change deploys
the homepage, a frontend change deploys the staff UI, and a backend change restarts
the API/ASGI services after validation. The organization profile deploys nothing.

Automatic deployment is gated by configuration and readiness, not enabled merely
by publishing workflow files. Read the backend-owned
[CI/CD runbook](https://github.com/Avtoyon/backend/blob/main/deployment/CI-CD.md)
for the current installation, exact settings, branch protection, migration policy,
deployment checks and rollback procedure.
