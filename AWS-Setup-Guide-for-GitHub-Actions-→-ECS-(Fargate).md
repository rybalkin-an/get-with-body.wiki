# AWS Setup Guide for GitHub Actions → ECS (Fargate)

This document explains **everything that must be configured in AWS** for this repository to:
- Build & publish Docker images to GHCR
- Deploy the image to **AWS ECS Fargate**
- Authenticate securely using **AWS STS (OIDC)** (no long‑lived AWS keys)

---

## Architecture Overview

GitHub Release → GitHub Actions  
1. Build Docker image  
2. Push to GHCR  
3. Assume AWS role via OIDC  
4. Register new ECS task definition  
5. Update ECS service  
6. App runs on public IP

---

## 1. AWS Prerequisites

- AWS account (Free Tier is sufficient)
- Region chosen (example: `eu-central-1`)
- Default VPC available

---

## 2. Create ECS Cluster

1. AWS Console → **ECS**
2. **Clusters → Create cluster**
3. Select **Networking only (AWS Fargate)**
4. Cluster name:
   ```
   my-cluster
   ```
5. Create cluster

---

## 3. Create ECS Task Execution Role

This role is used by ECS to:
- Pull container images
- Write logs to CloudWatch

1. AWS Console → **IAM → Roles → Create role**
2. Trusted entity: **AWS service**
3. Use case: **Elastic Container Service**
4. Select:
   - **Elastic Container Service Task Execution Role**
5. Role name:
   ```
   ecsTaskExecutionRole
   ```
6. Create role

The policy `AmazonECSTaskExecutionRolePolicy` will be attached automatically.

---

## 4. Create Task Definition (Fargate)

1. ECS → **Task definitions → Create**
2. Launch type: **Fargate**
3. Task definition name:
   ```
   GitHubActionsDeploy
   ```
4. Task execution role:
   ```
   ecsTaskExecutionRole
   ```
5. CPU: `0.25 vCPU`
6. Memory: `0.5 GB`
7. Container:
   - Name: `app`
   - Image: `ghcr.io/<owner>/<repo>:latest`
   - Port: `80`
   - Logging: CloudWatch (`/ecs/GitHubActionsDeploy`)

---

## 5. Create ECS Service

1. ECS → **Clusters → my-cluster → Services → Create**
2. Launch type: **Fargate**
3. Task definition: `GitHubActionsDeploy`
4. Service name:
   ```
   my-service
   ```
5. Desired tasks: `1`
6. Networking:
   - VPC: default
   - Subnets: all
   - Auto-assign public IP: **ENABLED**
7. Security group:
   - Inbound rule: TCP 80 from `0.0.0.0/0`

---

## 6. Create GitHub OIDC Provider in AWS

1. AWS Console → **IAM → Identity providers**
2. **Add provider**
3. Type: **OpenID Connect**
4. Provider URL:
   ```
   https://token.actions.githubusercontent.com
   ```
5. Audience:
   ```
   sts.amazonaws.com
   ```
6. Add provider

---

## 7. Create GitHub Actions IAM Role

### 7.1 Create Role

1. IAM → **Roles → Create role**
2. Trusted entity: **Web identity**
3. Provider: `token.actions.githubusercontent.com`
4. Audience: `sts.amazonaws.com`
5. Role name:
   ```
   github-actions-ecs-deploy
   ```

### 7.2 Trust Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:<OWNER>/<REPO>:*"
        }
      }
    }
  ]
}
```

---

## 8. Attach Permissions to GitHub Role

Attach these policies to `github-actions-ecs-deploy`:

### 8.1 ECS permissions
- `AmazonECS_FullAccess`

### 8.2 PassRole permission (required)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::<ACCOUNT_ID>:role/ecsTaskExecutionRole"
    }
  ]
}
```

---

## 9. Required GitHub Secrets

Repository → **Settings → Secrets → Actions**

| Name | Value |
|----|----|
| AWS_ROLE_ARN | arn of `github-actions-ecs-deploy` |
| AWS_REGION | e.g. `eu-central-1` |
| ECS_CLUSTER | ECS cluster name |
| ECS_SERVICE | ECS service name |
| CONTAINER_NAME | `app` |

---

## 10. How to Access the App

After deployment:
- GitHub Actions **Deploy job → Summary**
- Public DNS printed
- Open:
  ```
  http://<public-dns>
  ```

---

## 11. Notes & Best Practices

- Public IP is fine for testing
- For production, use **Application Load Balancer**
- Avoid long-lived AWS keys
- Account ID is **not secret**
- Restrict trust policy to tags/releases for better security

---

## 12. Troubleshooting

| Error | Cause |
|----|----|
| Cannot assume role | OIDC provider missing or trust policy wrong |
| RegisterTaskDefinition denied | ECS permissions missing |
| iam:PassRole denied | PassRole policy missing |
| App not reachable | Port mismatch or SG missing rule |

---

✅ You are now fully set up to deploy via GitHub Actions + AWS ECS.
