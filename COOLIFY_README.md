# Any-Sync Docker Compose - Coolify Deployment Guide

This version of the docker-compose file is optimized for deployment on Coolify without requiring the `make` command.

## Quick Start

1. Create a new "Docker Compose" project in Coolify
2. Copy the contents of `docker-compose.coolify.yml` as your `docker-compose.yml`
3. Copy the following files to your Coolify project:
   - `docker-compose.coolify.yml` → `docker-compose.yml`
   - `Dockerfile-init-env`
   - `docker-generateconfig/init-env.sh`
   - `docker-generateconfig/env.py` (for version fetching)
   - `docker-generateconfig/env-requirements.txt`
   - `Dockerfile-generateconfig-anyconf`
   - `Dockerfile-generateconfig-processing`
   - `docker-generateconfig/anyconf.sh`
   - `docker-generateconfig/processing.sh`
   - `docker-generateconfig/setListenIp.py`
   - `docker-generateconfig/etc/` (entire directory)
4. Configure the environment variables in Coolify's environment variable tab
5. Deploy

## Environment Variables

### Mandatory Variables (Marked with !)

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| ! EXTERNAL_LISTEN_HOST | The external IP address or hostname where nodes will listen for connections. This is **critical** for network connectivity. | - | **YES** |

### Optional Variables - Network Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| EXTERNAL_LISTEN_HOSTS | Additional external hosts (space separated) | (empty) |
| STORAGE_DIR | Directory for persistent storage | ./storage |

### Optional Variables - MinIO Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| AWS_ACCESS_KEY_ID | MinIO access key | minio_access_key |
| AWS_SECRET_ACCESS_KEY | MinIO secret key | minio_secret_key |
| MINIO_BUCKET | MinIO bucket name | minio-bucket |
| MINIO_PORT | MinIO server port | 9000 |
| MINIO_WEB_PORT | MinIO console web port | 9001 |

### Optional Variables - Version Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| ANY_SYNC_NODE_VERSION | Version of any-sync-node. Use "prod" or "stage1" for auto-fetch, or specific version like "v0.10.1" | prod |
| ANY_SYNC_FILENODE_VERSION | Version of any-sync-filenode. Use "prod" or "stage1" for auto-fetch, or specific version like "v0.10.0" | prod |
| ANY_SYNC_COORDINATOR_VERSION | Version of any-sync-coordinator. Use "prod" or "stage1" for auto-fetch, or specific version like "v0.8.0" | prod |
| ANY_SYNC_CONSENSUSNODE_VERSION | Version of any-sync-consensusnode. Use "prod" or "stage1" for auto-fetch, or specific version like "v0.5.0" | prod |

### Optional Variables - Software Versions

| Variable | Description | Default |
|----------|-------------|---------|
| MONGO_VERSION | MongoDB version | 7.0.28 |
| REDIS_VERSION | Redis version | 7.2.0-v6 |
| MINIO_VERSION | MinIO version | RELEASE.2024-07-04T14-25-45Z |

### Optional Variables - Memory Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| ANY_SYNC_DAEMONS_MEMORY_LIMIT | Memory limit for all any-sync daemons | 500M |

### Optional Variables - Advanced Configuration

These variables have defaults that should work for most deployments. Only change them if you need custom ports or advanced configuration.

| Variable | Description | Default |
|----------|-------------|---------|
| MONGO_1_PORT | MongoDB port | 27001 |
| REDIS_PORT | Redis port | 6379 |
| REDIS_MAXMEMORY | Redis max memory | 256mb |

## Port Configuration

The following ports are used by default. You can override them if needed:

| Service | Port | QUIC Port | API Port | Metric Port |
|---------|------|-----------|----------|-------------|
| Node 1 | 1001 | 1011 | 8081 | 8001 |
| Node 2 | 1002 | 1012 | 8082 | 8002 |
| Node 3 | 1003 | 1013 | 8083 | 8003 |
| Coordinator | 1004 | 1014 | - | 8004 |
| Filenode | 1005 | 1015 | - | 8005 |
| Consensus Node | 1006 | 1016 | - | 8006 |

## Coolify Environment Variable Setup

In Coolify, go to your project's environment variables tab and add:

```
# Mandatory
EXTERNAL_LISTEN_HOST=!<your-server-ip>

# Optional - MinIO
AWS_ACCESS_KEY_ID=minio_access_key
AWS_SECRET_ACCESS_KEY=minio_secret_key
MINIO_BUCKET=minio-bucket

# Optional - Versions (use "prod" or "stage1" for latest, or specific version)
ANY_SYNC_NODE_VERSION=prod
ANY_SYNC_FILENODE_VERSION=prod
ANY_SYNC_COORDINATOR_VERSION=prod
ANY_SYNC_CONSENSUSNODE_VERSION=prod

# Optional - Storage
STORAGE_DIR=./storage

# Optional - Memory
ANY_SYNC_DAEMONS_MEMORY_LIMIT=500M
```

## After Deployment

Once deployed, you can find the client configuration file at:
- `./etc/client.yml`

Upload this file to your Anytype client app to connect to your self-hosted network.

See: https://doc.anytype.io/anytype-docs/data-and-security/self-hosting#switching-between-networks

## Troubleshooting

If deployment fails, check the logs for:
1. `init-env` service - ensures .env file is generated correctly
2. `generateconfig-anyconf` - ensures network configuration is created
3. `generateconfig-processing` - ensures node configurations are processed
4. `mongo-1` - ensure MongoDB replica set is initialized
5. `minio` - ensure MinIO is healthy before bucket creation

## Notes

- The `EXTERNAL_LISTEN_HOST` variable is **mandatory** and must be set to your server's external IP address
- Using "prod" or "stage1" for version variables will automatically fetch the latest compatible versions from the Anytype API
- All data is persisted in the `./storage` directory (or custom STORAGE_DIR)
- The first deployment may take longer as images need to be pulled