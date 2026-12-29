# Deployment Guide

## Overview

homeapp uses **GitHub Actions** for CI/CD to bundle `service/` and all locked production dependencies from `uv.lock` directly into a single deployment artifact for both AWS Lambda functions (no Lambda Layers required).

---

## Prerequisites

### AWS Resources (Manual Setup)

| Resource | Name | Description |
|----------|------|-------------|
| **Lambda Function** | `lambda-home-api` | API handler |
| **Lambda Function** | `lambda-home-batch` | Batch handler |
| **API Gateway** | `homeapp-http-api` | HTTP API (rate: 5/sec, quota: 100/day) |
| **S3 Bucket** | `homeapp-archive` | Transaction archives |
| **EventBridge Rule** | `homeapp-monthly-batch` | Monthly trigger (Toronto ET) |
| **IAM Role** | `homeapp-lambda-role` | Lambda execution role |
| **IAM Role** | `GitHubActions-HomeApp` | GitHub Actions deployment role (OIDC) |

### IAM Permissions for Lambda

| Service | Actions |
|---------|---------|
| **CloudWatch Logs** | CreateLogGroup, CreateLogStream, PutLogEvents |
| **S3** | PutObject, GetObject (on `homeapp-archive/*`) |

### IAM Permissions for GitHub Actions

| Action | Resource |
|--------|----------|
| `lambda:GetFunction` | `HomeApp-LambdaFunction-*` |
| `lambda:GetFunctionConfiguration` | `HomeApp-LambdaFunction-*` |
| `lambda:UpdateFunctionCode` | `HomeApp-LambdaFunction-*` |

### GitHub Secrets

| Secret | Description |
|--------|-------------|
| `AWS_ROLE_ARN` | IAM role ARN for OIDC authentication |

---

## Bundled Dependencies

On every push to `main`, `.github/workflows/deploy.yml` exports frozen production dependencies from `uv.lock`, installs `x86_64-manylinux2014` Python `3.14` binary wheels alongside `service/` into `dist/package`, and deploys that artifact to both `lambda-home-api` and `lambda-home-batch`.

| Package | Purpose |
|---------|---------|
| `aws-lambda-powertools[tracer]` | Logging, tracing |
| `pydantic` | Data validation |
| `pydantic-settings` | Settings management |
| `pymongo` | MongoDB driver |

> **Note:** Updating dependencies in `pyproject.toml` + `uv.lock` deploys automatically on push to `main`.

---

## GitHub Actions Setup (OIDC)

### 1. Create OIDC Identity Provider

1. IAM → Identity providers → Add provider
2. Provider type: **OpenID Connect**
3. Provider URL: `https://token.actions.githubusercontent.com`
4. Audience: `sts.amazonaws.com`

### 2. Create IAM Role

1. IAM → Roles → Create role
2. Trusted entity: **Custom trust policy**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
      },
      "StringLike": {
        "token.actions.githubusercontent.com:sub": "repo:YOUR_GITHUB_USERNAME/LambdaApps:*"
      }
    }
  }]
}
```

3. Add inline policy for Lambda deployment:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "lambda:GetFunction",
      "lambda:GetFunctionConfiguration",
      "lambda:UpdateFunctionCode"
    ],
    "Resource": [
      "arn:aws:lambda:ca-central-1:*:function:lambda-home-*"
    ]
  }]
}
```

### 3. Add GitHub Secret

- Name: `AWS_ROLE_ARN`
- Value: `arn:aws:iam::ACCOUNT_ID:role/GitHubActions-HomeApp`

---

## GitHub Actions Workflow

### Trigger

- Push to `main` branch
- Manual dispatch

### Jobs

1. **test**: Run pytest unit tests
2. **deploy**: Package and deploy both Lambda functions

### Workflow File

`.github/workflows/deploy.yml`

---

## Environment Variables

### API Lambda (`lambda-home-api`)

| Variable | Required | Description |
|----------|----------|-------------|
| `MONGODB_URI` | ✅ | MongoDB connection string |
| `MONGODB_DATABASE` | ✅ | Database name (`homeapp`) |

### Batch Lambda (`lambda-home-batch`)

| Variable | Required | Description |
|----------|----------|-------------|
| `MONGODB_URI` | ✅ | MongoDB connection string |
| `MONGODB_DATABASE` | ✅ | Database name (`homeapp`) |
| `S3_BUCKET_NAME` | ✅ | Archive bucket (`homeapp-archive`) |

---

## Local Development

### Setup

```bash
# Clone repository
git clone <repo-url>
cd LambdaApps

# Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install dependencies
uv sync --all-extras

# Set environment variables
export MONGODB_URI="mongodb+srv://..."
export MONGODB_DATABASE="homeapp"
export S3_BUCKET_NAME="homeapp-archive"
```

### Running Tests

```bash
uv run pytest tests/unit/ -v
```

### Running Linter

```bash
uv run ruff check service/
```

---

## Deployment Checklist

### First-Time Setup

- [ ] Create MongoDB Atlas cluster and get connection string
- [ ] Create S3 bucket for archives
- [ ] Create IAM role for Lambda execution
- [ ] Create OIDC provider and GitHub Actions IAM role
- [ ] Create Lambda functions
- [ ] Create HTTP API Gateway
- [ ] Create EventBridge rule for batch job
- [ ] Configure GitHub secret (`AWS_ROLE_ARN`)
- [ ] Push to main branch to trigger deployment

### Regular Deployment

- [ ] Push to main branch
- [ ] Verify GitHub Actions pass
- [ ] Check Lambda logs in CloudWatch

### Dependency Updates

- [ ] Update `pyproject.toml` (if changing version constraints)
- [ ] Run `uv lock --upgrade && uv sync --all-extras`
- [ ] Run `uv run pytest tests/unit/ -v`
- [ ] Push to `main` (GitHub Actions bundles and deploys automatically)

---

## Monitoring & Troubleshooting

### CloudWatch Log Groups

- `/aws/lambda/lambda-home-api`
- `/aws/lambda/lambda-home-batch`

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Import error | Missing or incompatible dependency | Check `pyproject.toml` / `uv.lock` and re-run deploy workflow |
| Timeout | Long-running operation | Increase Lambda timeout |
| MongoDB connection error | Network/credentials | Check VPC config, verify URI |
| Permission denied (S3) | IAM role missing permissions | Update IAM policy |
| GitHub Actions auth failure | OIDC misconfigured | Check trust policy and secret |
