# Arcane Docker

🔐 **Default Credentials**
Username / Nom d'utilisateur: `arcane`
Password / Mot de passe: `arcane-admin`

### What is Arcane?

Arcane is a modern, self-hosted platform that enables you to manage and deploy your Docker containers through an intuitive web interface. It simplifies container orchestration while maintaining enterprise-grade security and scalability.

### Prerequisites

Before deploying Arcane Docker, you must generate authentication keys and tokens to ensure secure communication:

1. **Generate Authentication Keys**: Create secure API keys for service authentication
2. **Generate Access Tokens**: Generate JWT tokens or similar authentication tokens for client access

**Generate keys with this command:**
```bash
openssl rand -hex 32 && openssl rand -hex 32
```

### Key Features

- Containerized architecture for easy deployment
- Secure authentication system
- Scalable microservices infrastructure
- Docker Compose ready