# Setting Up OIDC Connection to Google Cloud

This guide walks you through setting up OpenID Connect (OIDC) authentication between GitHub Actions and Google Cloud Platform (GCP), allowing secure authentication without storing long-lived service account keys.

## Prerequisites

- A Google Cloud Platform account with appropriate permissions
- A GitHub repository with Actions enabled
- `gcloud` CLI installed locally (for setup)

## Step 1: Enable Required Google Cloud APIs

```bash
gcloud services enable iamcredentials.googleapis.com
gcloud services enable cloudresourcemanager.googleapis.com
gcloud services enable sts.googleapis.com
```

## Step 2: Create a Service Account

```bash
# Set your project ID
export PROJECT_ID="your-gcp-project-id"

# Create service account
gcloud iam service-accounts create github-actions-oidc \
  --display-name="GitHub Actions OIDC" \
  --project="${PROJECT_ID}"

# Grant necessary roles to the service account
gcloud projects add-iam-policy-binding "${PROJECT_ID}" \
  --member="serviceAccount:github-actions-oidc@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role="roles/viewer"
```

## Step 3: Create Workload Identity Pool

```bash
# Create workload identity pool
gcloud iam workload-identity-pools create "github-pool" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --display-name="GitHub Actions Pool"

# Get the pool ID
gcloud iam workload-identity-pools describe "github-pool" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --format="value(name)"
```

## Step 4: Create Workload Identity Provider

```bash
# Set your GitHub organization and repository
export GITHUB_ORG="your-github-org"
export GITHUB_REPO="your-repo-name"

# Create the provider
gcloud iam workload-identity-pools providers create-oidc "github-provider" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --workload-identity-pool="github-pool" \
  --display-name="GitHub Provider" \
  --attribute-mapping="google.subject=assertion.sub,attribute.actor=assertion.actor,attribute.repository=assertion.repository,attribute.repository_owner=assertion.repository_owner" \
  --attribute-condition="assertion.repository_owner == '${GITHUB_ORG}'" \
  --issuer-uri="https://token.actions.githubusercontent.com"
```

## Step 5: Grant Service Account Access to Workload Identity

```bash
# Allow the workload identity to impersonate the service account
gcloud iam service-accounts add-iam-policy-binding \
  "github-actions-oidc@${PROJECT_ID}.iam.gserviceaccount.com" \
  --project="${PROJECT_ID}" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/github-pool/attribute.repository/${GITHUB_ORG}/${GITHUB_REPO}"
```

Note: Get your project number with:
```bash
export PROJECT_NUMBER=$(gcloud projects describe "${PROJECT_ID}" --format="value(projectNumber)")
```

## Step 6: Configure GitHub Secrets

Add the following secrets to your GitHub repository (Settings → Secrets and variables → Actions):

1. **GCP_WORKLOAD_IDENTITY_PROVIDER**: The full identifier of the workload identity provider
   ```bash
   # Get the value with:
   gcloud iam workload-identity-pools providers describe "github-provider" \
     --project="${PROJECT_ID}" \
     --location="global" \
     --workload-identity-pool="github-pool" \
     --format="value(name)"
   ```
   
   Format: `projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/github-pool/providers/github-provider`

2. **GCP_SERVICE_ACCOUNT**: The email of the service account
   ```
   github-actions-oidc@${PROJECT_ID}.iam.gserviceaccount.com
   ```

## Step 7: Test the Connection

Push a commit to the main branch or manually trigger the workflow to test the OIDC authentication.

## Security Best Practices

1. **Least Privilege**: Grant only the minimum permissions required to your service account
2. **Attribute Conditions**: Use attribute conditions to restrict which repositories can authenticate
3. **Audit Logs**: Enable and monitor Cloud Audit Logs for the service account
4. **Regular Review**: Periodically review and rotate service account permissions

## Troubleshooting

### Authentication Fails

- Verify the workload identity provider configuration
- Check that the service account has the correct IAM bindings
- Ensure the GitHub repository matches the attribute condition

### Permission Denied

- Verify the service account has the necessary roles
- Check project-level IAM policies
- Ensure APIs are enabled in your GCP project

## Additional Resources

- [Google Cloud Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation)
- [GitHub Actions OIDC](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect)
- [google-github-actions/auth](https://github.com/google-github-actions/auth)
