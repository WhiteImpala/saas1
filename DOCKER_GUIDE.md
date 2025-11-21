# Docker Deployment Guide for CloudSync Landing Page

## Prerequisites

- Docker installed (version 20.10+)
- Docker Compose installed (version 1.29+)
- Git (optional, for version control)

## Quick Start

### 1. Build and Run with Docker Compose

```bash
# Navigate to the project directory
cd /home/anwaar/dev/tests/test1

# Build and start the container
docker-compose up -d

# View logs
docker-compose logs -f

# Stop the container
docker-compose down
```

### 2. Access the Application

Open your browser and navigate to:
- **Local**: `http://localhost`
- **Remote Server**: `http://your-server-ip`

## Docker Commands

### Build the Image

```bash
docker build -t cloudsync:latest .
```

### Run Container Directly (without Docker Compose)

```bash
docker run -d \
  --name cloudsync-landing \
  -p 80:80 \
  -v $(pwd)/index.html:/usr/share/nginx/html/index.html:ro \
  -v $(pwd)/styles.css:/usr/share/nginx/html/styles.css:ro \
  -v $(pwd)/script.js:/usr/share/nginx/html/script.js:ro \
  cloudsync:latest
```

### View Container Status

```bash
# List running containers
docker-compose ps

# View logs
docker-compose logs -f cloudsync-app

# Access container shell
docker exec -it cloudsync-landing /bin/sh
```

### Stop and Remove

```bash
# Stop container
docker-compose stop

# Remove container and volumes
docker-compose down -v

# Remove image
docker rmi cloudsync:latest
```

## File Structure

```
/home/anwaar/dev/tests/test1/
├── Dockerfile              # Docker image configuration
├── docker-compose.yml      # Docker Compose orchestration
├── nginx.conf             # Nginx web server configuration
├── index.html             # HTML landing page
├── styles.css             # CSS styling
├── script.js              # JavaScript functionality
└── .dockerignore           # (optional) Files to exclude from build
```

## Configuration

### Environment Variables

Create a `.env` file to customize settings:

```env
NGINX_HOST=localhost
NGINX_PORT=80
```

### Port Mapping

Modify `docker-compose.yml` to change ports:

```yaml
ports:
  - "8080:80"  # Access at http://localhost:8080
  - "8443:443" # HTTPS support
```

## Performance Optimization

### Enable Caching

The Nginx configuration includes:
- Gzip compression for faster loading
- Browser caching for static assets (1 year expiry)
- HTTP/2 support (with SSL configuration)

### Container Resources

Limit resource usage in `docker-compose.yml`:

```yaml
services:
  cloudsync-app:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 256M
        reservations:
          cpus: '0.25'
          memory: 128M
```

## SSL/TLS Configuration

### Using Let's Encrypt with Certbot

1. Install Certbot on your server
2. Generate certificates:

```bash
sudo certbot certonly --standalone -d yourdomain.com
```

3. Mount certificates in `docker-compose.yml`:

```yaml
volumes:
  - /etc/letsencrypt/live/yourdomain.com:/etc/nginx/certs:ro
```

4. Update nginx.conf with SSL configuration (see comments in docker-compose.yml)

## Deployment Scenarios

### Development

```bash
docker-compose up
```

### Production

```bash
docker-compose -f docker-compose.yml up -d
docker-compose logs -f
```

### CI/CD Pipeline

```bash
# Build image
docker build -t cloudsync:$(git rev-parse --short HEAD) .

# Push to registry
docker push your-registry/cloudsync:$(git rev-parse --short HEAD)

# Deploy
docker-compose pull
docker-compose up -d
```

## Troubleshooting

### Port Already in Use

```bash
# Find process using port 80
sudo lsof -i :80

# Use different port
docker run -p 8080:80 cloudsync:latest
```

### Container Won't Start

```bash
# Check logs
docker-compose logs cloudsync-app

# Verify image
docker images | grep cloudsync
```

### File Permission Issues

```bash
# Ensure files are readable
chmod 644 index.html styles.css script.js

# Rebuild
docker-compose build --no-cache
```

## Security Best Practices

- ✅ Non-root user in container (Nginx default)
- ✅ Read-only volumes for web files
- ✅ Security headers configured
- ✅ Health checks enabled
- ✅ Restart policy set
- ✅ Network isolation with custom bridge

## Monitoring

### Health Check

```bash
# Check container health
docker inspect --format='{{.State.Health.Status}}' cloudsync-landing
```

### View Nginx Status

```bash
docker exec cloudsync-landing wget -q -O - http://localhost/nginx-status
```

## Scaling

### Multiple Instances

Update `docker-compose.yml`:

```yaml
services:
  cloudsync-app:
    deploy:
      replicas: 3
```

Then use a load balancer like Traefik or HAProxy.

## Resources

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Container Security Best Practices](https://docs.docker.com/engine/security/)
