# Infrastructure

This folder contains everything needed to deploy the sketches project as a containerized application with a reverse proxy.

## What Are Containers?

Containers are lightweight, standalone packages that include everything needed to run an application: code, runtime, libraries, and system tools. Unlike traditional virtual machines, containers share the host operating system's kernel, making them fast to start and efficient with resources.

Think of a container like a shipping container for software—it packages your app in a standardized way that runs consistently across any environment, whether that's your laptop, a test server, or production.

## Why nerdctl Instead of Docker?

This project uses [nerdctl](https://github.com/containerd/nerdctl) instead of Docker for container operations. nerdctl is a Docker-compatible CLI for [containerd](https://containerd.io/), the industry-standard container runtime.

**Key reasons for choosing nerdctl:**

- **Docker-compatible**: Uses the same commands you already know (`build`, `run`, `compose`)
- **Rootless by default**: Run containers without root privileges for better security
- **Lightweight**: No daemon overhead; containerd is simpler to run
- **Open standard**: Built on containerd, which is a CNCF graduated project used by Kubernetes

If you prefer Docker, you can simply replace `nerdctl` with `docker` in the justfile commands.

## What Is Caddy?

[Caddy](https://caddyserver.com/) is a modern, production-ready web server that handles reverse proxying, HTTPS, and more.

**Why we chose Caddy:**

- **Automatic HTTPS**: Caddy automatically obtains and renews SSL certificates from Let's Encrypt—no manual certificate management
- **Simple configuration**: The Caddyfile syntax is clean and readable compared to nginx or Apache configs
- **Secure defaults**: Ships with sensible security headers and modern TLS settings out of the box
- **Zero-downtime reloads**: Configuration changes don't drop connections

In this setup, Caddy sits in front of the sketches app, handling SSL termination and proxying requests to the Node.js server.

## Project Structure

```
infra/
├── Caddyfile           # Caddy reverse proxy configuration
├── docker-compose.yaml # Container orchestration
├── justfile            # Build and deployment commands
└── README.md           # This file
```

## Build & Deploy Instructions

### Prerequisites

- [nerdctl](https://github.com/containerd/nerdctl) (or Docker)
- [just](https://github.com/casey/just) command runner (optional, but recommended)

### Building the Image

From the project root directory:

```bash
# Using just (recommended)
just build

# Or manually with nerdctl
nerdctl build . -t sketches:latest

# Or with Docker
docker build . -t sketches:latest
```

This creates a multi-stage build that:
1. Installs dependencies and builds the SvelteKit app
2. Creates a minimal production image with only the built assets

### Configuring Caddy

Before deploying, update `Caddyfile`:

1. Replace `sketches.your-website.com` with your actual domain
2. Uncomment and set your email for Let's Encrypt notifications:
   ```
   email you@cool.com
   ```

### Deploying

Ensure ports 80 and 443 are open on your server, then:

```bash
# Using just
just up

# Or manually
nerdctl compose -f infra/docker-compose.yaml up -d
```

### Stopping the Stack

```bash
# Using just
just down

# Or manually
nerdctl compose -f infra/docker-compose.yaml down
```

### Viewing Logs

```bash
# Sketches app logs
nerdctl logs sketches-server

# Caddy logs
nerdctl logs caddy
```

## Volumes

The docker-compose setup creates two persistent volumes:

- **caddy_data**: Stores SSL certificates (important—don't delete!)
- **caddy_config**: Caches Caddy configuration
