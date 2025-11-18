# Iron Bank PostgreSQL Example

Deploy PostgreSQL from Iron Bank to ECS Fargate.

## GitLab CI Variables

```bash
# Required
IRONBANK_IMAGE=registry1.dso.mil/ironbank/postgres/postgresql12:12.14
APPLICATION_NAME=postgres-db
CONTAINER_PORT=5432
HEALTH_CHECK_PATH=/  # Note: PostgreSQL typically doesn't expose HTTP health checks

# Database configuration
ENVIRONMENT_VARIABLES="POSTGRES_DB=myapp,POSTGRES_USER=appuser,PGDATA=/var/lib/postgresql/data"
DATABASE_CREDENTIALS_SECRET_ARN=arn:aws:secretsmanager:region:account:secret:postgres-creds

# Storage
EFS_FILESYSTEM_ID=fs-xxxxxxxxx  # For database persistence
CONTAINER_DATA_PATH=/var/lib/postgresql/data

# Infrastructure
VPC_ID=vpc-xxxxxxxxx
PRIVATE_SUBNETS=subnet-aaaa,subnet-bbbb
TASK_SECURITY_GROUP_IDS=sg-xxxxxxxxx  # Must allow port 5432
TASK_EXECUTION_ROLE_ARN=arn:aws:iam::account:role/ecsTaskExecutionRole
TASK_ROLE_ARN=arn:aws:iam::account:role/ecsTaskRole

# Note: PostgreSQL doesn't need ALB typically
# ALB_LISTENER_ARN=  # Leave empty for database-only deployment
```

## Notes

- PostgreSQL runs as a service, not web application
- Requires persistent storage (EFS recommended)
- Security groups must allow PostgreSQL port (5432)
- Database credentials should be stored in AWS Secrets Manager
- Consider using RDS instead for production databases
