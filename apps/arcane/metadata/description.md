# Arcane

### What is Arcane?

Arcane is a modern, self-hosted web UI for managing Docker and Docker Swarm — think containers, images, volumes, networks, ports, and Compose projects all from one place, plus a typed REST API and a companion CLI. It goes well beyond a basic dashboard: multi-host management via agents, image-update detection with optional auto-update/auto-heal, Trivy vulnerability scanning, GitOps, notifications, and full RBAC with OIDC SSO.

### Prerequisites

During installation, Runtipi will request an 'Encryption Key', and an 'Initial Admin Password'.

**An Encryption Key can be generated with the following command:**
```bash
openssl rand -hex 32
```
**Initial Admin Password**
The Initial Admin Password must comply with the Arcane [Password Policy](https://getarcane.app/docs/access/account-recovery#password-policy)—a string between 12 and 120 characters, with at least one uppercase, one lowercase, a number and a symbol.

Log in with the username 'admin' and your password from above. It is recommended you change the password once logged in under the users' Account section.