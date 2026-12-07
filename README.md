# Node.js CI/CD Deployment with Docker & GitHub Actions

This repository contains the complete project setup demonstrated in the video for deploying a containerized Node.js Express application to a private VPS using GitHub Actions.

## Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yml      # GitHub Actions CI/CD workflow
├── Dockerfile              # Docker image instructions (Node 22 Alpine)
├── docker-compose.yml      # Docker Compose service & port configuration
├── index.js                # Express server entry point
├── package.json            # Project metadata, scripts, and dependencies
└── .gitignore              # Ignored files (node_modules, .env, SSH keys)
```

## Quick Setup Guide

### 1. Local Testing
```bash
npm install
npm start
# Or test with Docker Compose:
docker compose up -d --build
```

### 2. Server (VPS) Setup
1. SSH into your Ubuntu VPS and install Docker.
2. Clone your GitHub repository onto the server:
   ```bash
   git clone <your-repo-url>
   cd nodejs-app-deploy-gh-actions
   docker compose up -d --build
   ```

### 3. Configure SSH Keys & GitHub Secrets
1. Generate an SSH key pair locally (do **not** commit these keys to Git):
   ```bash
   ssh-keygen -t rsa -b 4096 -C "hostinger@vps" -f ./private
   ```
2. Copy the contents of `private.pub` into `~/.ssh/authorized_keys` on your VPS.
3. In your GitHub repository, go to **Settings → Secrets and variables → Actions** and add:
   - `SSH_HOST`: Your VPS IP address
   - `SSH_KEY`: The full contents of the `private` key file
4. Update the `cd` path inside `.github/workflows/deploy.yml` if your repository folder name on the server differs.
