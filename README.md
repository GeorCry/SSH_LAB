# SSH & Docker Infrastructure Lab

This repository contains a practice lab for configuring secure SSH access and Docker networking.

## What I practiced here:

1. **Docker Compose:** Deployed an isolated SSH server container (`rastasheep/ubuntu-sshd`).
2. **SSH Key Authentication:** Generated ED25519 keys and configured passwordless login.
3. **SSH Config:** Created a `~/.ssh/config` alias for quick access.
4. **SSH Tunneling:** Configured Local Port Forwarding (`ssh -L`) to access closed services.
5. **Security & Firewall:** Bound Docker ports to `127.0.0.1` to prevent exposing services to the public internet (bypassing Docker's default firewall behavior).

## Files:

- `docker-compose.yml` - The configuration for the SSH lab (with secure port binding).

_Note: Private keys and sensitive data are excluded via `.gitignore`._
