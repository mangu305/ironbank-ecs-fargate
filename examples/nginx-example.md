# Iron Bank NGINX Example

Deploy NGINX from Iron Bank to ECS Fargate.

## GitLab CI Variables

```bash
# Required
IRONBANK_IMAGE=registry1.dso.mil/ironbank/nginx/nginx:1.24
APPLICATION_NAME=nginx-web
CONTAINER_PORT=80
HEALTH_CHECK_PATH=/
LISTENER_RULE_PATH_PATTERN=/web/*

# Infrastructure (adjust to your environment)
VPC_ID=vpc-xxxxxxxxx
PRIVATE_SUBNETS=subnet-aaaa,subnet-bbbb
TASK_SECURITY_GROUP_IDS=sg-xxxxxxxxx
TASK_EXECUTION_ROLE_ARN=arn:aws:iam::account:role/ecsTaskExecutionRole
TASK_ROLE_ARN=arn:aws:iam::account:role/ecsTaskRole
ALB_LISTENER_ARN=arn:aws:elasticloadbalancing:region:account:listener/app/alb/xxx

# Optional: Custom configuration
ENVIRONMENT_VARIABLES="NGINX_HOST=0.0.0.0,NGINX_PORT=80"
EFS_FILESYSTEM_ID=fs-xxxxxxxxx  # For serving static files
CONTAINER_DATA_PATH=/usr/share/nginx/html
```

## Result

- NGINX web server running on ECS Fargate
- Accessible via ALB at path `/web/*`
- Static files served from EFS (optional)
- Health checks on root path `/`
