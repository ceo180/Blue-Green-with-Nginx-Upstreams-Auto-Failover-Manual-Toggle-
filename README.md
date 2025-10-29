# Blue/Green Deployment with Nginx Auto-Failover

## Overview

This project implements a Blue/Green deployment strategy for Node.js applications using Nginx as a reverse proxy with automatic failover capabilities. When the primary (Blue) instance fails, Nginx automatically routes traffic to the backup (Green) instance with zero downtime.

## Architecture
```
Client → Nginx (Port 8080) → Blue App (Port 8081) [Primary]
                           ↘ Green App (Port 8082) [Backup]
```

### Components

- **Nginx**: Reverse proxy with health checking and automatic failover
- **Blue App**: Primary application instance
- **Green App**: Backup application instance (standby)

## Features

✅ **Zero-downtime failover** - Automatic switch from Blue to Green on failure  
✅ **Smart retry logic** - Nginx retries failed requests to backup upstream  
✅ **Health monitoring** - Continuous health checks with fast failure detection  
✅ **Header preservation** - App headers (`X-App-Pool`, `X-Release-Id`) forwarded to clients  
✅ **Parameterized configuration** - Fully configurable via environment variables  
✅ **Fast failure detection** - Tight timeouts (2-3s) for quick failover

## Prerequisites

- Docker
- Docker Compose
- curl (for testing)

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/ceo180/hng13-stage2-devops.git
cd hng13-stage2-devops
```

### 2. Configure Environment Variables
```bash
# Copy example environment file
cp .env.example .env

# The .env file is already configured with the correct images:
# BLUE_IMAGE=yimikaade/wonderful:blue
# GREEN_IMAGE=yimikaade/wonderful:green
```

### 3. Start the Services
```bash
# Start all services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f
```

### 4. Verify Deployment
```bash
# Test the version endpoint
curl http://localhost:8080/version

# Expected response:
# X-App-Pool: blue
# X-Release-Id: v1.0.0-blue
```

## Testing Failover

### Baseline Test (Blue Active)
```bash
# Multiple requests should all go to Blue
for i in {1..10}; do
  curl -s http://localhost:8080/version | grep -o '"pool":"[^"]*"'
done

# Output: All should show "pool":"blue"
```

### Trigger Failover
```bash
# Induce error on Blue (directly to app, not through Nginx)
curl -X POST http://localhost:8081/chaos/start?mode=error

# Or trigger timeout
curl -X POST http://localhost:8081/chaos/start?mode=timeout
```

### Verify Automatic Switch to Green
```bash
# Immediate request through Nginx
curl http://localhost:8080/version

# Should return 200 with:
# X-App-Pool: green
# X-Release-Id: v1.0.0-green

# Multiple requests - should all succeed with Green
for i in {1..20}; do
  curl -s -w "Status: %{http_code}\n" http://localhost:8080/version | grep -E '(pool|Status)'
done

# All should return Status: 200
# All should show pool: green
```

### Stop Chaos (Restore Blue)
```bash
# Stop chaos mode on Blue
curl -X POST http://localhost:8081/chaos/stop

# Wait for Blue to recover (5-10 seconds)
sleep 10

# New requests will gradually return to Blue
curl http://localhost:8080/version
```

## API Endpoints

### Through Nginx (Port 8080)

- `GET /version` - Returns app version and pool information
- `GET /healthz` - Health check endpoint

### Direct Access (Chaos Control)
**Blue (Port 8081):**
- `POST /chaos/start?mode=error` - Trigger 500 errors
- `POST /chaos/start?mode=timeout` - Trigger timeouts
- `POST /chaos/stop` - Stop chaos mode

**Green (Port 8082):**
- Same endpoints as Blue

## Configuration Details

### Nginx Failover Settings
```nginx
upstream backend {
    server app_blue:3000 max_fails=2 fail_timeout=5s;
    server app_green:3000 backup;
}
```

**Key parameters:**
- `max_fails=2` - Mark server as down after 2 failures
- `fail_timeout=5s` - Server is down for 5 seconds before retry
- `backup` - Green only used when Blue fails

### Timeout Configuration
```nginx
proxy_connect_timeout 2s;    # Connection timeout
proxy_send_timeout 3s;       # Send timeout
proxy_read_timeout 3s;       # Read timeout
```

**Retry Logic:**
```nginx
proxy_next_upstream error timeout http_500 http_502 http_503 http_504;
proxy_next_upstream_tries 2;
proxy_next_upstream_timeout 5s;
```

## Troubleshooting

### Issue: Failover not happening

**Check:**
1. Nginx configuration: `docker-compose exec nginx nginx -t`
2. Upstream health: `curl http://localhost:8081/healthz`
3. Nginx logs: `docker-compose logs nginx`

### Issue: Headers not forwarding

**Test headers:**
```bash
curl -I http://localhost:8080/version
```

### Issue: Connection refused
**Check:**
1. Containers running: `docker-compose ps`
2. Port mapping: `docker port app_blue`

## File Structure
```
.
├── docker-compose.yml          # Service orchestration
├── nginx-template.conf         # Nginx configuration template
├── nginx.conf                  # Base nginx config
├── .env                        # Environment variables (gitignored)
├── .env.example               # Example environment config
├── README.md                   # This file
└── DECISION.md                # Design decisions
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `BLUE_IMAGE` | Docker image for Blue | `yimikaade/wonderful:blue` |
| `GREEN_IMAGE` | Docker image for Green | `yimikaade/wonderful:green` |
| `ACTIVE_POOL` | Active pool | `blue` |
| `RELEASE_ID_BLUE` | Blue release ID | `v1.0.0-blue` |
| `RELEASE_ID_GREEN` | Green release ID | `v1.0.0-green` |
| `PORT` | App internal port | `3000` |

## Cleanup
```bash

# Stop services
docker-compose down

# Remove volumes
docker-compose down -v
```

## Author
**Emmanuel Oshike**  
DevOps Intern - Stage 2  
Slack: @ceo180

---

**Last Updated:** October 2025
