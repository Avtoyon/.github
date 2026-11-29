# Local workspace guide

The `AvtoYon` parent folder contains **only the four independent repositories**.
Start here when taking over work from the complete folder. The public
[repository map](WORKSPACE.md) describes component responsibilities and domains.

```text
AvtoYon/
  backend/               Backend repository
  frontend/               Staff application repository
  homepage/              Public website repository
  github-org-profile/    Organization/profile repository and shared navigation
```

Read the selected repository's `AGENTS.md` and README before editing. Run Git,
builds and browser QA from inside that repository, not from the parent folder.
Use the repository names shown above. Existing runtime, package and database
identifiers remain compatible when a repository or local folder is renamed.

## Where local material belongs

| Material | Location relative to AvtoYon/ | Policy |
| --- | --- | --- |
| Complete operational handover | `backend/.local/HANDOVER.md` | Local-only, supplied with the full workspace |
| Dated server/data readiness | `backend/.local/docs/operations/deployment-readiness.md` | Local operational evidence, not public launch confirmation |
| Original developer handover | `backend/.local/autocrm-handover/` | Preserve original bytes; ignored by Git |
| Downloaded database backup | `backend/.local/deployment-backups/` | Private business data; ignored by Git |
| Earlier recovery checkpoint | `backend/.local/workspace-recovery/checkpoints/` | Private pending patches, untracked sources and checksum records |
| Repository-only layout verification | `backend/.local/reorganizations/2026-11-29-repos-only/` | Move baseline, archived root notes and integrity proof |
| Original source logo and asset notes | `homepage/docs/brand/` | Maintained design source; excluded from published website files |
| Original brand PDF | `homepage/docs/brand/original-guidelines.pdf` | Canonical preserved source |
| Visual design rules | `homepage/DESIGN.md` | Read before brand/UI changes |
| Component/API/history notes | Each repository's `docs/` | Maintain one owner and link to it |

The backend's `.local/` directory is Git-ignored and separate from runtime source.
Do not upload its contents, use them as customer-facing media, or include them in
release archives. Original files were relocated, not discarded. Old root notes
are archived under the reorganization record; current instructions use this layout.
The full private handover is optional in a fresh Git clone and is not published
through the organization repository.

## Taking over safely

1. Read the relevant `AGENTS.md`, README and `docs/README.md`.
2. If supplied, read `backend/.local/HANDOVER.md` for pending code changes,
   recovery instructions and the unfinished DNS/TLS steps.
3. Inspect Git status in each repository before reset, pull, cleanup or deployment.
   Documentation commits do not automatically contain local application patches.
4. Verify the current state rather than treating old test counts or target URLs
   as proof of live readiness. Follow the existing deployment runbooks.
5. Preserve original handover/backup material and create a new recovery checkpoint
   before structural changes. Keep private operational notes out of public docs.

The private entry points are shown as paths rather than public Markdown links:
they exist in the supplied workspace but are intentionally absent from GitHub.
