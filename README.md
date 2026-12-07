# idp-team-platform-requests

What the platform team asks the internal developer platform (IDP) for. The platform team is the first team
to use its own golden paths (customer zero), so this repository is also the template for every
`idp-team-<name>-requests` repository that follows.

A request is a short YAML file. Merge it to `main` and Argo CD (OpenShift GitOps) applies it to the cluster;
Crossplane then creates the resource, for example an S3 bucket. Remove the file and the resource is deleted,
unless its golden path keeps it. Rebuilding a cluster never deletes resources (ADR-0019 in the `idp-rosa`
repository).

## Layout

| Path | Holds |
|---|---|
| `storage/` | Storage requests, for example S3 buckets, one file each |

## Working on this repository

Changes reach `main` only through pull requests, squash merged, with signed Conventional Commits and a generated
changelog: see [CONTRIBUTING.md](CONTRIBUTING.md). Run `make help` for the targets, and `make hooks` once after
cloning.

The repository is public: never commit account ids, emails, credentials or internal hostnames.
