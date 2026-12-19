# AGENTS.md

Guidelines for AI coding agents and contributors working in `pocket-id-template`.

## Repository Purpose

Sanitized public Docker Compose template for running Pocket ID (passkey-first OIDC provider) behind a same-host reverse proxy with loopback-only port publishing (`127.0.0.1:14111`) and hardened container defaults.

## Tier 0 Sanitization Rules (Mandatory)

This is a **public template repository**. Never commit:

- `.env` files, real `ID_HOST` domains, `ENCRYPTION_KEY` values, OIDC client secrets, or `pocket-id-export*.zip` backups
- `data/` or `cache/` runtime directories
- Personal usernames, hostnames, or private IP addresses

## Configuration & Drift Rules

- Keep `compose.yaml` image references pinned by digest (`ghcr.io/pocket-id/pocket-id:v3@sha256:...`) with `pull_policy: missing`.
- Keep container hardening intact (`read_only: true`, `cap_drop: [ALL]`, `no-new-privileges:true`, loopback-only `127.0.0.1:14111:14111`, `pids_limit`, `mem_limit`, `tmpfs` with `noexec,nosuid,nodev`).
- Keep `.env.example` and `README.md` synchronized with `compose.yaml` (`environment` keys always override `env_file`).

## Verification Before Opening a PR

```bash
# Validate compose interpolation with dummy values in a temporary env file
betterleaks dir .
docker compose config --quiet   # requires temporary .env with ID_HOST and ENCRYPTION_KEY + empty data/ cache/
```
