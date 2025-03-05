## Introduction

This template includes:

- [Nx](https://nx.dev/) workspace
- Api app (in progress)
- Admin UI app with [React Admin](https://marmelab.com/react-admin/)
  - React Admin Data Provider
  - React Admin Auth Provider with [Firebase Auth](https://firebase.google.com/docs/auth)
  - Login, Password Reset Pages
  - Sample Dashboard, Posts resource
- Admin Api app with [Fastify](https://fastify.dev/)
- GCP compliant logger format with [Pino](https://getpino.io/)
- CI/CD with GitHub Actions
  - Separate workflows for pull requests checks (lint, test) and deployment
  - Deployment to Google Cloud Run using Environments

## Setup

### Requirements

- [Node.js](https://nodejs.org/) v20 or later
- [pnpm](https://pnpm.io/) v9 or later

### Create a new GitHub repository

Use this template by creating a new repository and clicking the "Use this template" button on 
[repository page](https://github.com/startupsdna-tools/backend-template).

### Clone the repository

```bash
git clone <repository-url>
```

### Install dependencies

```bash
pnpm install
```

### Configure local environment

Create a `.env.local` file in the root of the repository and add the following environment variables:

```dotenv
# Admin Auth (required)
ADMIN_AUTH_PROJECT_ID=
ADMIN_AUTH_TENANT_ID=
VITE_ADMIN_AUTH_API_KEY=
VITE_ADMIN_AUTH_TENANT_ID=${ADMIN_AUTH_TENANT_ID}

# Admin Auth (optional)
VITE_ADMIN_AUTH_EMAIL=
VITE_ADMIN_AUTH_PASSWORD=
```

## Development

//todo: write instruction for development

## Deployment

Deployment is done automatically by GitHub Actions. It deploys [Cloud Run](https://cloud.google.com/run) service on [Google Cloud Platform](https://cloud.google.com).

### Prepare Google Cloud Platform

1. Create a new project on Google Cloud Platform.

2. Enable the following services:
   - Cloud Run
   - Artifact Registry
   - Secret Manager
   - Identity Platform

3. Create Service Account for deployment (with GitHub Actions) with the following roles:
   - Service Account User
   - Cloud Run Admin
   - Artifact Registry Admin
   - Storage Object Admin

   3.1. Create a new Service Account key in JSON format and save it for later.

4. Create a new Artifact Registry repository for Docker images.
   - Name (example): `backend`
   - Region: choose region where you are going to deploy services


### Configure GitHub Actions

Add the following to your repository [Actions Secrets and Variables](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/store-information-in-variables) for each environment:

> Some of the environment variables are secrets and should be stored in GitHub Secrets.

1. Google Cloud Platform environment variables:
   - `GCP_CREDENTIALS`: **Secret**. Google Cloud Service Account key in JSON format. Make it single line.
   - `GCP_PROJECT`: Google Cloud Project ID to deploy services.
   - `GCP_REGION`: Default Google Cloud Region for services.
   - `DOCKER_REPOSITORY`: Google Cloud Artifact Registry repository name.

2. Admin service environment variables:
   - `ADMIN_AUTH_API_KEY`: Firebase API Key for Admin Auth.
   - `ADMIN_AUTH_TENANT_ID`: GCP Identity Platform Tenant ID.
   - `ADMIN_API_BASE_URL`: Base URL for Admin API service (usually available after deploying api service).

    
### Configure SQL Database for Drizzle ORM

1. Create a new SQL Database on Google Cloud Platform.
2. Create a new database and user.
3. Create a new Secret in Google Cloud Secret Manager with the following name and value:
   - Name: `DB_URL`
   - Value: `postgresql://{user}:{password}@{host}:{port}/{database}?schema=public`
4. Make sure to add the following roles to the Compute Engine Service Account `{projectId}-compute@developer.gserviceaccount.com`:
   - Cloud SQL Client
   - Secret Manager Secret Accessor
5. Uncomment service environment variables for DB_URL in these files:
   - `deployment/api/service.yaml`
   - `deployment/admin-api/service.yaml`
   - `deployment/db/job.yaml`
