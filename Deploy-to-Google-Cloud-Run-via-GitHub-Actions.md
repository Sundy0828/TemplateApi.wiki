## Deploy to Google Cloud Run via GitHub Actions

This project can automatically deploy to Google Cloud Run whenever changes are merged into the `main` branch.

---

### 1. Create a Google Cloud Project

1. Go to https://console.cloud.google.com
2. Create a new project
3. Copy your Project ID for later use

---

### 2. Enable Required APIs

Inside your Google Cloud project, enable:

- Cloud Run API
- Artifact Registry API
- IAM API

Go to:

APIs & Services → Library

Search and enable each one.

---

### 3. Create an Artifact Registry Repository

Go to:

Artifact Registry → Repositories → Create Repository

Use:

- Format: Docker
- Name: templateapi
- Region: us-central1 or your preferred region

---

### 4. Create a Service Account for GitHub Actions

Go to:

IAM & Admin → Service Accounts → Create Service Account

Name it:

    github-actions-deployer

Grant the following roles:

- Cloud Run Admin
- Artifact Registry Administrator
- Service Account User

Click Done.

---

### 5. Generate the Service Account Key

1. Open the service account you just created
2. Go to the Keys tab
3. Click Add Key → Create New Key
4. Choose JSON
5. Download the file

The contents of this file will be used as a GitHub secret.

Do not commit this file to your repository.

---

### 6. Add GitHub Repository Secrets

In your GitHub repository:

Settings → Secrets and variables → Actions → New repository secret

Add the following secrets:

GCP_PROJECT_ID  
Value: your-google-cloud-project-id

GCP_SA_KEY  
Value: paste the entire contents of the downloaded JSON file

---

### 7. Configure MongoDB for Production

Cloud Run does not provide MongoDB.

Recommended option:
Use MongoDB Atlas free tier for production.

In Cloud Run:

Cloud Run → Your Service → Edit & Deploy New Revision → Variables & Secrets

Add environment variables:

    MongoDb__ConnectionString
    MongoDb__DatabaseName

Use double underscores for nested configuration binding in .NET.

Do not store secrets inside appsettings.json.

---

### 8. GitHub Actions Workflow

Create this file:

    .github/workflows/deploy.yml

Paste the following:

name: Deploy to Cloud Run

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    permissions:
      contents: read
      id-token: write

    steps:
      - uses: actions/checkout@v4

      - uses: google-github-actions/auth@v2
        with:
          credentials_json: ${{ secrets.GCP_SA_KEY }}

      - uses: google-github-actions/setup-gcloud@v2

      - name: Configure Docker
        run: gcloud auth configure-docker us-central1-docker.pkg.dev

      - name: Build and Push Image
        run: |
          docker build -t us-central1-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID }}/templateapi/templateapi .
          docker push us-central1-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID }}/templateapi/templateapi

      - name: Deploy to Cloud Run
        run: |
          gcloud run deploy templateapi \
            --image us-central1-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID }}/templateapi/templateapi \
            --region us-central1 \
            --platform managed \
            --allow-unauthenticated

---

### Deployment Flow

When you merge into main:

1. GitHub Actions builds your Docker image
2. Pushes it to Artifact Registry
3. Deploys a new Cloud Run revision
4. Your API is updated automatically
