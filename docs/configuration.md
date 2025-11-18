# Configuration Guide

## Required GitLab CI Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `IRONBANK_IMAGE` | Full Iron Bank image URI | `registry1.dso.mil/ironbank/redhat/ubi/ubi8:latest` |
| `VPC_ID` | AWS VPC identifier | `vpc-12345678` |
| `PRIVATE_SUBNETS` | Comma-separated subnet IDs | `subnet-aaaa,subnet-bbbb` |
| `TASK_SECURITY_GROUP_IDS` | Security group IDs | `sg-12345678` |
| `TASK_EXECUTION_ROLE_ARN` | ECS task execution role | `arn:aws:iam::123456789012:role/ecsTaskExecutionRole` |
| `TASK_ROLE_ARN` | ECS task role | `arn:aws:iam::123456789012:role/ecsTaskRole` |
| `ALB_LISTENER_ARN` | ALB listener ARN | `arn:aws:elasticloadbalancing:...` |

## Optional Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `APPLICATION_NAME` | `ironbank-app` | Name for your application |
| `CONTAINER_PORT` | `8080` | Port your container exposes |
| `HEALTH_CHECK_PATH` | `/health` | Health check endpoint |
| `DESIRED_COUNT` | `2` | Number of container instances |
| `CONTAINER_CPU` | `1024` | CPU units (256, 512, 1024, 2048, 4096) |
| `CONTAINER_MEMORY` | `2048` | Memory in MiB |

## Environment Variables

Set custom environment variables using:
```
ENVIRONMENT_VARIABLES="KEY1=value1,KEY2=value2,KEY3=value3"
```

Example:
```
ENVIRONMENT_VARIABLES="LOG_LEVEL=INFO,DEBUG_MODE=false,API_URL=https://api.example.com"
```

## Database Configuration

| Variable | Description |
|----------|-------------|
| `DATABASE_ENDPOINT` | Database hostname |
| `DATABASE_PORT` | Database port (default: 5432) |
| `DATABASE_NAME` | Database name |
| `DATABASE_CREDENTIALS_SECRET_ARN` | AWS Secrets Manager secret ARN |

## Storage Options

### EFS (Recommended for multi-instance)
```
EFS_FILESYSTEM_ID=fs-12345678
EFS_ACCESS_POINT_ID=fsap-12345678  # Optional but recommended
CONTAINER_DATA_PATH=/app/data
```

### EBS (Single instance only)
```
EBS_VOLUME_ID=vol-12345678
CONTAINER_DATA_PATH=/app/data
```

## Load Balancer Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `LISTENER_RULE_PATH_PATTERN` | `/*` | ALB path pattern |
| `LISTENER_RULE_PRIORITY` | `100` | Rule priority (1-50000) |

## Security

### Iron Bank Registry Access
```
REPO_CREDENTIALS_SECRET_ARN=arn:aws:secretsmanager:region:account:secret:ironbank-creds
```

Secret format:
```json
{
  "username": "your-ironbank-username",
  "password": "your-ironbank-password"
}
```

## Common Patterns

### Web Application
```bash
IRONBANK_IMAGE=registry1.dso.mil/ironbank/nginx/nginx:latest
CONTAINER_PORT=80
HEALTH_CHECK_PATH=/
LISTENER_RULE_PATH_PATTERN=/app/*
```

### API Service
```bash
IRONBANK_IMAGE=registry1.dso.mil/ironbank/nodejs/nodejs:latest
CONTAINER_PORT=3000
HEALTH_CHECK_PATH=/health
ENVIRONMENT_VARIABLES="NODE_ENV=production,PORT=3000"
```

### Database
```bash
IRONBANK_IMAGE=registry1.dso.mil/ironbank/postgres/postgresql:latest
CONTAINER_PORT=5432
EFS_FILESYSTEM_ID=fs-12345678
CONTAINER_DATA_PATH=/var/lib/postgresql/data
```
