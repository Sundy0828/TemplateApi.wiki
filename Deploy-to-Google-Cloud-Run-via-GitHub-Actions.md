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

### 3. Create a Service Account for GitHub Actions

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

### 4. Generate the Service Account Key

1. Open the service account you just created
2. Go to the Keys tab
3. Click Add Key → Create New Key
4. Choose JSON
5. Download the file

The contents of this file will be used as a GitHub secret.

Do not commit this file to your repository.

---

### 5. Add GitHub Repository Secrets

In your GitHub repository:

Settings → Secrets and variables → Actions → New repository secret

Add the following secrets:

GCP_PROJECT_ID  
Value: your-google-cloud-project-id

GCP_SA_KEY  
Value: paste the entire contents of the downloaded JSON file

MONGO_CONN  
Value: paste the entire contents of the mongodb string eg. `mongodb+srv://xxx:xxx@xxx.xxx.mongodb.net`