# cursoradk
CursorADK MCP Server repository

## Features

- **OIDC Authentication to Google Cloud**: Secure authentication using OpenID Connect (OIDC) for GitHub Actions workflows, eliminating the need for long-lived service account keys.

## Setup

### Google Cloud OIDC Configuration

To set up OIDC authentication with Google Cloud Platform, see the [GCP OIDC Setup Guide](./GCP_OIDC_SETUP.md).

This allows GitHub Actions workflows to authenticate to Google Cloud without storing service account keys as secrets.

## Workflows

- **Deploy to Google Cloud with OIDC** (`.github/workflows/gcp-oidc.yml`): Authenticates to GCP using OIDC and verifies the connection.
