<!-- markdownlint-disable MD041 -- PR template; the git host supplies the title -->
<!--
PR title = the squash-merge commit on main. It must be a Conventional Commit, e.g.
  feat(storage): request a bucket for build artifacts
  fix(storage): turn on versioning for the build artifacts bucket
See CONTRIBUTING.md for types and scopes.
-->

## What and why

<!-- One or two sentences. Link issues with "Refs: #123". -->

## Effect on the cluster

<!-- What Argo CD will create, change or delete once this merges. Say so if it deletes anything. Never paste secrets. -->

## Checklist

- [ ] PR title is a Conventional Commit; `!` added if consumers must act (breaking change)
- [ ] `make changelog` run and `CHANGELOG.md` committed
- [ ] `make lint` passes locally
- [ ] Nothing private committed: no account ids, emails, credentials or internal hostnames
