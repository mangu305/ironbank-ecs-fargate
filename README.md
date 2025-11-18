# Generic Iron Bank ECS Fargate Deployment

Deploy any Iron Bank container to AWS ECS Fargate using CloudFormation and GitLab CI.

## Features

- **Container Agnostic**: Works with any Iron Bank container image
- **Configurable**: Flexible environment variables, health checks, and resource settings
- **Storage Options**: Support for EFS, EBS, or no persistent storage
- **Database Ready**: Optional database connection configuration
- **Load Balanced**: Automatic ALB target group and listener rule creation
- **Secure**: Iron Bank registry credential support

## Quick Start

1. **Set Required Variables in GitLab CI**:
   ```bash
   IRONBANK_IMAGE=registry1.dso.mil/ironbank/redhat/ubi/ubi8:latest
   VPC_ID=vpc-xxxxxxxxx
   PRIVATE_SUBNETS=subnet-aaaa,subnet-bbbb
   TASK_SECURITY_GROUP_IDS=sg-xxxxxxxxx
   TASK_EXECUTION_ROLE_ARN=arn:aws:iam::account:role/ecsTaskExecutionRole
   TASK_ROLE_ARN=arn:aws:iam::account:role/ecsTaskRole
   ALB_LISTENER_ARN=arn:aws:elasticloadbalancing:region:account:listener/app/alb/xxx
   ```

2. **Customize Your Application** (Optional):
   ```bash
   APPLICATION_NAME=my-app
   CONTAINER_PORT=8080
   HEALTH_CHECK_PATH=/health
   ENVIRONMENT_VARIABLES="LOG_LEVEL=INFO,DEBUG=false"
   ```

3. **Push to GitLab**: The CI pipeline will automatically deploy your container

## Supported Iron Bank Images

This template works with any Iron Bank container. Examples:

- **Web Servers**: nginx, httpd, caddy
- **Databases**: postgresql, mysql, mongodb
- **Applications**: redis, elasticsearch, grafana
- **Custom Apps**: Any Iron Bank containerized application

## Configuration

### Required Parameters
- `IRONBANK_IMAGE`: Full Iron Bank image URI
- `VPC_ID`: Your AWS VPC ID
- `PRIVATE_SUBNETS`: Comma-separated subnet IDs
- `TASK_SECURITY_GROUP_IDS`: Security group IDs
- `TASK_EXECUTION_ROLE_ARN`: ECS task execution role
- `TASK_ROLE_ARN`: ECS task role
- `ALB_LISTENER_ARN`: Application Load Balancer listener

### Optional Parameters
- `APPLICATION_NAME`: Custom application name (default: ironbank-app)
- `CONTAINER_PORT`: Port your container exposes (default: 8080)
- `HEALTH_CHECK_PATH`: Health check endpoint (default: /health)
- `ENVIRONMENT_VARIABLES`: Custom env vars (KEY=VALUE,KEY2=VALUE2)
- `DATABASE_ENDPOINT`: Database hostname (if needed)
- `EFS_FILESYSTEM_ID`: EFS for persistent storage
- `EBS_VOLUME_ID`: EBS for persistent storage (single instance only)

## Examples

See the `examples/` directory for:
- NGINX web server configuration
- PostgreSQL database setup
- Redis cache deployment
- Custom application examples

## Documentation

- [Configuration Guide](docs/configuration.md)
- [Environment Variables](docs/environment-variables.md)
- [Storage Options](docs/storage.md)
- [Troubleshooting](docs/troubleshooting.md)

## Architecture

```
Internet Gateway
    |
Application Load Balancer
    |
ECS Fargate Service
    |
Iron Bank Container
    |
Optional: RDS/EFS/EBS
```

## Security

- All containers use Iron Bank hardened images
- Private subnets with no internet access
- IAM roles follow least privilege principle
- Optional secrets management integration
- Support for private registry authentication

## Support

This template is designed to be infrastructure-as-code for Iron Bank containers in AWS ECS Fargate environments.
