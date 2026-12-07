# idp-team-platform-requests

The platform team's requests to the IDP (customer zero). Part of the internal developer platform (IDP); the clusters, ADRs and runbooks live in the
sibling `idp-rosa` repository. Read its `CLAUDE.md` and ADRs before changing how things work here.

## Rules

- Git workflow (ADR-0018): never commit to `main`; branch as `<type>/<short-desc>`; commit only when asked.
  Conventional Commits with a required scope from: `storage scripts docs claude repo ci deps changelog`.
  Lowercase imperative subject, `!` for breaking (see CONTRIBUTING.md). Commits are SSH-signed. Never use
  `--no-verify`, `--no-gpg-sign` or force-push. Before opening/updating a PR: `make changelog TITLE="<pr title>"`
  and commit `CHANGELOG.md`. Use the `conventional-pr` skill.
- Host-neutral: say "the git host" or "the git repo", never a provider name, except in the git host adapter files
  (`.github/`, `scripts/git-host-settings.sh`, `cliff.toml`).
- The repo is public: never commit secrets, account ids, emails or internal hostnames.
- Every IDP repository name starts with `idp-` (team request repos: `idp-team-<name>-requests`).
- Requests use the golden-path APIs in `idp-gitops/apis/`; never write cloud resources directly.
- Removing or renaming a request can delete its resource and data: treat it as a breaking change (`!`).

## Commands

```bash
make help          # all targets
make hooks         # once after cloning
make lint          # every pre-commit hook on all files
make changelog TITLE="<pr title>"
make git-host-settings   # read-only; APPLY=1 applies main protection
```
