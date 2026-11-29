# Autoyon repository guide

Autoyon is automotive retail/POS, inventory and store-management software. The
public business brand artwork says AVTOYON. Repositories are named by role:
`backend`, `frontend` and `homepage`.

## Components and maintained documentation

| Repository | Role / intended domain | Start here |
| --- | --- | --- |
| [backend](https://github.com/Avtoyon/backend) | Django backend, `api.autoyon.uz` | [README](https://github.com/Avtoyon/backend/blob/main/README.md), [docs index](https://github.com/Avtoyon/backend/blob/main/docs/README.md) |
| [frontend](https://github.com/Avtoyon/frontend) | React staff application, `app.autoyon.uz` | [README](https://github.com/Avtoyon/frontend/blob/main/README.md), [docs index](https://github.com/Avtoyon/frontend/blob/main/docs/README.md) |
| [homepage](https://github.com/Avtoyon/homepage) | Static public business homepage, `autoyon.uz` | [README](https://github.com/Avtoyon/homepage/blob/main/README.md), [design guide](https://github.com/Avtoyon/homepage/blob/main/DESIGN.md), [docs index](https://github.com/Avtoyon/homepage/blob/main/docs/README.md) |
| [.github](https://github.com/Avtoyon/.github) | Organization profile and this navigation guide | [Profile source](../profile/README.md) |

Repository READMEs describe implemented modules and setup. `AGENTS.md` files
state naming and contribution boundaries. Historical reports belong under the
owning repository's `docs/history/`; API-change notes belong to the backend.
Use the current code/schema to resolve an old note, and avoid copying backend
contracts into frontend documentation where they can drift.

## Starting from a local workspace

Clone the repositories as siblings using their current names:

```sh
git clone git@github.com:Avtoyon/backend.git
git clone git@github.com:Avtoyon/frontend.git
git clone git@github.com:Avtoyon/homepage.git
git clone git@github.com:Avtoyon/.github.git github-org-profile
```

For the repository-only folder layout, read [the local workspace guide](LOCAL-WORKSPACE.md).
If `backend/.local/HANDOVER.md` is supplied in that full workspace, read it
before overwriting working copies. Inspect Git status first: documentation commits do not automatically
include pending application patches or deployment artifacts. A target hostname
in a README does not establish current public availability.

## Documentation boundaries

- Public customer content belongs in the homepage's published static files.
- Application setup and code/API notes belong in the respective repository.
- Private credentials, databases, business exports and operational recovery
  snapshots do not belong in the organization profile or example documentation.
- Keep original handover materials intact. Treat historical test counts and
  deployment notes as dated evidence rather than current test results.

The public profile should describe the business and link to these sources; it
should not duplicate private operational runbooks or claim unverified services.
