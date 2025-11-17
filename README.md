# Travel Management System (TMS) Frontend - Docker Deployment

Docker containerization setup for the Travel Management System frontend to enable all hospital branches to use a consistent, containerized deployment.

## 📋 Project Structure

```
tms-frontend-docker/
├── Dockerfile              # Multi-stage production build
├── .dockerignore          # Excludes unnecessary files from build context
├── docker-compose.yml     # Orchestration for frontend container
├── nginx.conf             # Main nginx configuration
├── default.conf           # Virtual host configuration
└── README.md             # This file
```

## 🐳 Docker Architecture

### Multi-Stage Build Strategy

1. **Build Stage**: Uses `node:20-alpine` to compile React + Vite application
2. **Production Stage**: Uses `nginx:alpine` for minimal, secure production image

### Key Features

✅ **Production-Ready**
- Multi-stage builds for optimized image size (~50MB)
- Health checks enabled
- Security headers configured
- Gzip compression enabled

✅ **SPA Routing**
- Automatic fallback to index.html for React Router
- Proper cache headers for static assets
- Development and production configurations

✅ **Performance Optimizations**
- Static asset caching (30 days)
- Gzip compression for text assets
- Worker process optimization
- Connection pooling

✅ **Security**
- Security headers (CSP, X-Frame-Options, X-XSS-Protection)
- Rate limiting zones
- Hidden server version
- Denial of hidden files access

## 🚀 Quick Start

### Prerequisites

- Docker (version 20.10+)
- Docker Compose (version 1.29+)
- Git

### Build the Docker Image

```bash
# Clone the travel-frontend repository
git clone https://github.com/suneethabulla/travel-frontend.git tms-frontend
cd tms-frontend

# Copy Docker configuration files
cp ../tms-frontend-docker/Dockerfile .
cp ../tms-frontend-docker/.dockerignore .
cp ../tms-frontend-docker/nginx.conf .
cp ../tms-frontend-docker/default.conf .
cp ../tms-frontend-docker/docker-compose.yml .
cp ../tms-frontend-docker/.env.example .env

# Build the image
docker build -t tms-frontend:latest \
  --build-arg VITE_API_BASE_URL=http://api-server:3001/api \
  .

# Or use docker-compose
docker-compose build
```

### Run the Container

#### Using Docker Compose (Recommended)

```bash
# Create .env file with your configuration
cat > .env << EOF
VITE_API_BASE_URL=http://api-service:3001/api
TMS_PORT=80
TMS_HTTPS_PORT=443
NODE_ENV=production
EOF

# Start the container
docker-compose up -d

# View logs
docker-compose logs -f tms-frontend
```

#### Using Docker CLI

```bash
docker run -d \
  --name tms-frontend \
  -p 80:80 \
  -e VITE_API_BASE_URL=http://api-service:3001/api \
  --restart unless-stopped \
  tms-frontend:latest
```

## 🔧 Configuration

### Environment Variables

Create `.env` file in the project root:

```env
# Backend API Base URL
VITE_API_BASE_URL=http://api-service:3001/api

# Docker ports
TMS_PORT=80
TMS_HTTPS_PORT=443
TMS_DEV_PORT=5173

# Node environment
NODE_ENV=production
```

### Build Arguments

```dockerfile
ARG VITE_API_BASE_URL=http://localhost:3000/api
ARG NODE_ENV=production
```

Pass custom values during build:

```bash
docker build \
  --build-arg VITE_API_BASE_URL=https://api.hospital.com/api \
  --build-arg NODE_ENV=production \
  -t tms-frontend:latest .
```

## 📊 Monitoring & Health Checks

### Health Endpoint

The container includes a health check endpoint at `GET /health`:

```bash
curl http://localhost/health
# Returns: "healthy"
```

### View Container Status

```bash
# Check container logs
docker-compose logs tms-frontend

# View container stats
docker stats tms-frontend

# Inspect container
docker inspect tms-frontend
```

### Performance Monitoring

The nginx configuration includes optimized settings for:
- Worker processes (auto-scaled)
- Connection pooling
- Gzip compression
- Rate limiting

## 🌐 Accessing the Application

- **Local**: `http://localhost`
- **Custom Host**: Update `/etc/hosts` and DNS records
- **Health Check**: `http://localhost/health`

## 📦 Deployment Scenarios

### Scenario 1: Single Branch Deployment

```bash
# On branch server
docker-compose up -d
```

### Scenario 2: Multiple Branch Deployment (Docker Swarm)

```bash
# Initialize swarm (on manager node)
docker swarm init

# Deploy stack
docker stack deploy -c docker-compose.yml tms-prod

# Scale services
docker service scale tms-frontend=3
```

### Scenario 3: Kubernetes Deployment

```bash
# Create ConfigMap for nginx
kubectl create configmap nginx-config --from-file=nginx.conf

# Deploy using manifests
kubectl apply -f k8s-deployment.yaml
```

## 🔐 Security Best Practices

### Security Headers Implemented

| Header | Value | Purpose |
|--------|-------|---------|
| X-Frame-Options | SAMEORIGIN | Prevent clickjacking |
| X-Content-Type-Options | nosniff | Prevent MIME sniffing |
| X-XSS-Protection | 1; mode=block | Enable XSS filter |
| Referrer-Policy | no-referrer-when-downgrade | Control referrer info |
| CSP | default-src 'self' | Restrict resource loading |

### Rate Limiting

- **General**: 10 req/s with 20 burst
- **API**: 30 req/s with 50 burst

## 🧪 Testing

### Build Test

```bash
# Test image builds successfully
docker build -t tms-frontend:test .

# Run test container
docker run -p 3000:80 tms-frontend:test

# Access in browser
open http://localhost:3000
```

### Container Logs

```bash
docker-compose logs --follow --tail=100 tms-frontend
```

## 🚢 CI/CD Integration

### GitHub Actions Example

```yaml
name: Build and Push TMS Frontend

on:
  push:
    branches: [ main ]
    paths:
      - 'src/**'
      - 'Dockerfile'

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Docker image
        run: |
          docker build -t tms-frontend:${{ github.sha }} .
      
      - name: Push to registry
        run: |
          docker tag tms-frontend:${{ github.sha }} ${{ secrets.REGISTRY }}/tms-frontend:latest
          docker push ${{ secrets.REGISTRY }}/tms-frontend:latest
```

## 📝 Troubleshooting

### Container won't start

```bash
# Check logs
docker logs tms-frontend

# Verify port availability
lsof -i :80

# Test nginx config
docker run --rm tms-frontend:latest nginx -t
```

### Build fails

```bash
# Clean build
docker-compose build --no-cache

# Check Node.js compatibility
docker run node:20-alpine node --version

# Verify package.json exists
ls -la package.json
```

### Slow performance

```bash
# Check resource usage
docker stats tms-frontend

# Optimize image layers
docker history tms-frontend:latest

# Enable profiling
docker stats --no-stream
```

## 📚 Reference

- [Docker Documentation](https://docs.docker.com/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Vite Documentation](https://vitejs.dev/)
- [React Documentation](https://react.dev/)
- [Node.js Alpine](https://hub.docker.com/_/node)

## 📄 License

This Docker configuration is part of the Hospital Management System project.

## 🤝 Support

For issues or questions regarding Docker deployment:

1. Check logs: `docker-compose logs`
2. Review configuration files
3. Consult troubleshooting section
4. Contact DevOps team

---

**Last Updated**: November 2025
**Version**: 1.0
**Status**: Production Ready ✅
