## Setup

Use this template by creating a new repository and clicking the "Use this template" button on 
[repository page](https://github.com/startupsdna-tools/backend-template).

### Install dependencies

```bash
pnpm install
```

## Development

//todo: write instruction for development

## Deployment

Deployment is done automatically by GitHub Actions. It deploys [Cloud Run](https://cloud.google.com/run) service on [Google Cloud Platform](https://cloud.google.com).

Add the following to your repository [Actions Secrets and Variables](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/store-information-in-variables) for each environment:

> Some of the environment variables are secrets and should be stored in GitHub Secrets.

1. Google Cloud Platform environment variables:
   - `GCP_CREDENTIALS`: **Secret**. Google Cloud Service Account key in JSON format. Make it single line.
   - `GCP_PROJECT`: Google Cloud Project ID to deploy services.
   - `GCP_REGION`: Default Google Cloud Region for services.
   - `DOCKER_REPOSITORY`: Google Cloud Artifact Registry repository name.

2. Firebase Auth environment variables:
   - `ADMIN_AUTH_API_KEY`: Firebase API Key for Admin Auth.
   - `ADMIN_AUTH_TENANT_ID`: GCP Identity Platform Tenant ID.
