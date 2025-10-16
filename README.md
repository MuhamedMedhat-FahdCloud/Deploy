<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# DEPLOYMENT.md

Here's your complete deployment documentation file. Save this content as `DEPLOYMENT.md`:

```markdown
# Docker + Nginx + Let's Encrypt SSL Deployment Guide

**Last Updated:** October 2025  
**Purpose:** Reusable deployment guide for any project requiring HTTPS with automatic SSL certificate renewal

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Initial Server Setup](#initial-server-setup)
3. [Project Structure](#project-structure)
4. [Template Files](#template-files)
5. [Deployment Process](#deployment-process)
6. [Troubleshooting](#troubleshooting)
7. [Maintenance](#maintenance)
8. [Quick Reference](#quick-reference)

---

## Prerequisites

Before starting any deployment, ensure you have:

- [ ] Domain name with DNS A record pointing to server IP
- [ ] VPS/Server with Ubuntu/Debian (minimum 2GB RAM)
- [ ] Root or sudo access
- [ ] Ports 80 and 443 open in firewall
- [ ] Basic knowledge of Docker and Docker Compose

**DNS Check:**
```

nslookup your-domain.com

# Should return your server IP

```

---

## Initial Server Setup

Run these commands on a fresh server (one-time setup):

```


# Update system

sudo apt update \&\& sudo apt upgrade -y

# Install Docker

curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Install Docker Compose

sudo apt install docker-compose -y

# Add user to docker group (optional, logout/login required)

sudo usermod -aG docker \$USER
newgrp docker

# Verify installation

docker --version
docker-compose --version

```

---

## Project Structure

Create this folder structure for **every new project**:

```

myproject/
├── docker-compose.yml          \# Main Docker configuration
├── init-letsencrypt.sh         \# SSL initialization script
├── nginx/
│   └── app.conf                \# Nginx configuration
├── certbot/
│   ├── conf/                   \# SSL certificates (auto-generated)
│   └── www/                    \# ACME challenge files (auto-generated)
├── Dockerfile                  \# Your application Dockerfile
├── (your app files)
└── DEPLOYMENT.md               \# This file

```

**Create structure:**
```

mkdir -p ~/myproject/{nginx,certbot/{conf,www}}
cd ~/myproject

```

---

## Template Files

### 1. docker-compose.yml

**Universal template - adjust service names and ports:**

```

version: '3.8'

services:

# ========================================

# YOUR APPLICATION SERVICE

# ========================================

app:
build: .
expose:
- "8080"  \# Internal port only (not exposed to host)
volumes:
- app-data:/app/data
environment:
- PORT=8080
- NODE_ENV=production  \# Adjust as needed
restart: unless-stopped
networks:
- app-network

# ========================================

# NGINX REVERSE PROXY

# ========================================

nginx:
image: nginx:alpine
ports:
- "80:80"
- "443:443"
volumes:
- ./nginx/app.conf:/etc/nginx/nginx.conf:ro
- ./certbot/conf:/etc/letsencrypt:ro
- ./certbot/www:/var/www/certbot:ro
depends_on:
- app
restart: unless-stopped
networks:
- app-network

# ========================================

# CERTBOT FOR SSL CERTIFICATES

# ========================================

certbot:
image: certbot/certbot:latest
volumes:
- ./certbot/conf:/etc/letsencrypt
- ./certbot/www:/var/www/certbot

    entrypoint: "/bin/sh -c 'trap exit TERM; while :; do certbot renew --webroot -w /var/www/certbot --quiet; sleep 12h & wait $${!}; done;'"
    networks:
      - app-network
    volumes:
app-data:

networks:
app-network:
driver: bridge

```

---

### 2. nginx/app.conf

**Universal Nginx configuration template:**

```

events {
worker_connections 1024;
}

http {
include /etc/nginx/mime.types;
default_type application/octet-stream;

    # ========================================
    # BACKEND CONFIGURATION
    # ========================================
    upstream backend {
        server app:8080;  # CHANGE: service_name:port
    }
    
    # ========================================
    # HTTP SERVER - Redirect to HTTPS
    # ========================================
    server {
        listen 80;
        server_name YOUR_DOMAIN.com;  # CHANGE THIS
        
        # Certbot ACME challenge
        location /.well-known/acme-challenge/ {
            root /var/www/certbot;
        }
        
        # Redirect all HTTP to HTTPS
        location / {
            return 301 https://$host$request_uri;
        }
    }
    
    # ========================================
    # HTTPS SERVER
    # ========================================
    server {
        listen 443 ssl http2;
        server_name YOUR_DOMAIN.com;  # CHANGE THIS
    
        # SSL Certificates
        ssl_certificate /etc/letsencrypt/live/YOUR_DOMAIN.com/fullchain.pem;  # CHANGE THIS
        ssl_certificate_key /etc/letsencrypt/live/YOUR_DOMAIN.com/privkey.pem;  # CHANGE THIS
    
        # SSL Configuration
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers HIGH:!aNULL:!MD5;
        ssl_prefer_server_ciphers off;
        ssl_session_cache shared:SSL:10m;
        ssl_session_timeout 10m;
    
        # Security Headers
        add_header Strict-Transport-Security "max-age=31536000" always;
        add_header X-Frame-Options "SAMEORIGIN" always;
        add_header X-Content-Type-Options "nosniff" always;
    
        # Proxy Configuration
        location / {
            proxy_pass http://backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            
            # Timeouts (adjust as needed)
            proxy_connect_timeout 60s;
            proxy_send_timeout 60s;
            proxy_read_timeout 60s;
            
            # WebSocket support (if needed)
            # proxy_http_version 1.1;
            # proxy_set_header Upgrade $http_upgrade;
            # proxy_set_header Connection "upgrade";
        }
    
        # Health check endpoint (optional)
        location /health {
            proxy_pass http://backend/health;
        }
    }
    }

```

---

### 3. init-letsencrypt.sh

**SSL certificate initialization script:**

```

\#!/bin/bash

# ============================================

# Let's Encrypt SSL Certificate Setup

# Run this ONCE per project deployment

# ============================================

# ============================================

# CONFIGURATION - UPDATE THESE VALUES

# ============================================

domains=(YOUR_DOMAIN.com www.YOUR_DOMAIN.com)  \# Add all domains/subdomains
email="your-email@example.com"  \# Your email for Let's Encrypt notifications
staging=0  \# Set to 1 for testing, 0 for production certificates

# ============================================

# DO NOT EDIT BELOW THIS LINE

# ============================================

data_path="./certbot/conf"
rsa_key_size=4096

# Check if certificates already exist

if [ -d "$data_path" ]; then
  read -p "⚠️  Existing data found. Continue and replace existing certificate? (y/N) " decision
  if [ "$decision" != "Y" ] \&\& [ "\$decision" != "y" ]; then
echo "Aborted."
exit
fi
fi

# Download recommended TLS parameters

if [ ! -e "$data_path/options-ssl-nginx.conf" ] || [ ! -e "$data_path/ssl-dhparams.pem" ]; then
echo "\#\#\# Downloading recommended TLS parameters..."
mkdir -p "$data_path"
  curl -s https://raw.githubusercontent.com/certbot/certbot/master/certbot-nginx/certbot_nginx/_internal/tls_configs/options-ssl-nginx.conf > "$data_path/options-ssl-nginx.conf"
curl -s https://raw.githubusercontent.com/certbot/certbot/master/certbot/certbot/ssl-dhparams.pem > "\$data_path/ssl-dhparams.pem"
echo "✅ TLS parameters downloaded"
fi

# Create dummy certificate to start nginx

echo "\#\#\# Creating dummy certificate for ${domains}..."
path="/etc/letsencrypt/live/${domains}"
mkdir -p "$data_path/live/${domains}"
docker compose run --rm --entrypoint "\
openssl req -x509 -nodes -newkey rsa:$rsa_key_size -days 1\
    -keyout '$path/privkey.pem' \
-out '\$path/fullchain.pem' \
-subj '/CN=localhost'" certbot
echo "✅ Dummy certificate created"

# Start nginx with dummy certificate

echo "\#\#\# Starting nginx..."
docker compose up --force-recreate -d nginx
echo "✅ Nginx started"

# Delete dummy certificate

echo "\#\#\# Deleting dummy certificate for ${domains}..."
docker compose run --rm --entrypoint "\
  rm -Rf /etc/letsencrypt/live/${domains} \&\& \
rm -Rf /etc/letsencrypt/archive/${domains} && \
  rm -Rf /etc/letsencrypt/renewal/${domains}.conf" certbot
echo "✅ Dummy certificate removed"

# Request real Let's Encrypt certificate

echo "\#\#\# Requesting Let's Encrypt certificate for ${domains[@]}..."
domain_args=""
for domain in "${domains[@]}"; do
domain_args="\$domain_args -d \$domain"
done

case "\$email" in
"") email_arg="--register-unsafely-without-email" ;;
*) email_arg="--email \$email" ;;
esac

if [ \$staging != "0" ]; then staging_arg="--staging"; fi

docker compose run --rm --entrypoint "\
certbot certonly --webroot -w /var/www/certbot \
\$staging_arg \
\$email_arg \
\$domain_args \
--rsa-key-size \$rsa_key_size \
--agree-tos \
--force-renewal" certbot

if [ \$? -eq 0 ]; then
echo "✅ Certificate obtained successfully"
else
echo "❌ Certificate request failed"
exit 1
fi

# Reload nginx to use new certificate

echo "\#\#\# Reloading nginx..."
docker compose exec nginx nginx -s reload
echo ""
echo "========================================="
echo "✅ DEPLOYMENT COMPLETE!"
echo "========================================="
echo "Your site should now be accessible via HTTPS"
echo "Test it: https://\${domains}"
echo "========================================="

```

---

## Deployment Process

Follow these steps **for every new project**:

### Step 1: Prepare Your Project

```


# Clone or upload your project

git clone your-repo.git ~/myproject
cd ~/myproject

# Copy template files into project

# (docker-compose.yml, nginx/app.conf, init-letsencrypt.sh)

```

### Step 2: Update Configuration Files

**Edit `init-letsencrypt.sh`:**
```

nano init-letsencrypt.sh

# Update these lines:

domains=(example.com www.example.com)
email="admin@example.com"
staging=1  \# Use 1 for first test

```

**Edit `nginx/app.conf`:**
```

nano nginx/app.conf

# Replace ALL occurrences of:

YOUR_DOMAIN.com → example.com

# Update backend service:

upstream backend {
server app:8080;  \# Change 'app' to your service name
}

```

**Edit `docker-compose.yml`:**
```

nano docker-compose.yml

# Update service names, ports, volumes as needed

```

### Step 3: Build and Initialize

```


# Build your application

docker compose build

# Make init script executable

chmod +x init-letsencrypt.sh

# Run initialization (creates dummy cert, then real cert)

./init-letsencrypt.sh

```

### Step 4: Verify Deployment

```


# Check all containers are running

docker compose ps

# Check nginx logs

docker compose logs nginx

# Check certbot logs

docker compose logs certbot

# Test HTTPS

curl -I https://your-domain.com

# Visit in browser

https://your-domain.com

```

### Step 5: Production Certificate

If testing was successful with `staging=1`:

```


# Edit init script

nano init-letsencrypt.sh

# Change: staging=0

# Re-run to get production certificate

./init-letsencrypt.sh

```

---

## Troubleshooting

### Problem: Nginx won't start - certificate not found

**Solution:**
```


# Run the initialization script

./init-letsencrypt.sh

# If that fails, check nginx config

docker compose logs nginx

# Verify domain in nginx config matches init script

grep "server_name" nginx/app.conf

```

### Problem: Port 80 or 443 already in use

**Solution:**
```


# Find what's using the ports

sudo netstat -tulpn | grep :80
sudo netstat -tulpn | grep :443

# Stop conflicting services

sudo systemctl stop apache2
sudo systemctl stop nginx

# Try again

docker compose up -d

```

### Problem: DNS not resolving

**Solution:**
```


# Check DNS propagation

nslookup your-domain.com
dig your-domain.com

# Wait for DNS propagation (can take up to 48 hours, usually minutes)

# Test with staging first

staging=1 in init-letsencrypt.sh

```

### Problem: Rate limit from Let's Encrypt

**Cause:** Too many certificate requests in short time

**Solution:**
```


# Always test with staging first

staging=1  \# in init-letsencrypt.sh

# Production rate limits:

# - 50 certificates per domain per week

# - 5 duplicate certificates per week

```

### Problem: Certificate renewal fails

**Solution:**
```


# Check certbot logs

docker compose logs certbot

# Test renewal manually

docker compose run --rm certbot renew --dry-run

# Force renewal

docker compose run --rm certbot renew --force-renewal
docker compose exec nginx nginx -s reload

```

### Problem: Application not accessible via HTTPS

**Solution:**
```


# Check nginx config

docker compose exec nginx nginx -t

# Verify upstream backend is correct

docker compose ps

# Check application logs

docker compose logs app

# Test internal connectivity

docker compose exec nginx ping app
docker compose exec nginx curl http://app:8080

```

---

## Maintenance

### Daily (Automated)

Certbot automatically checks and renews certificates every 12 hours (configured in docker-compose.yml).

### Monthly Checks

```


# Check certificate expiry

docker compose exec certbot certbot certificates

# Verify auto-renewal is working

docker compose logs certbot | grep renew

# Check nginx logs for errors

docker compose logs nginx --tail=100

```

### Quarterly Tasks

```


# Update Docker images

docker compose pull
docker compose up -d

# Clean up unused images

docker system prune -a

# Review security configurations

docker compose exec nginx nginx -t

```

### Certificate Manual Renewal

```


# Test renewal (dry-run)

docker compose run --rm certbot renew --dry-run

# Force renewal

docker compose run --rm certbot renew --force-renewal

# Reload nginx

docker compose exec nginx nginx -s reload

```

---

## Quick Reference

### Common Commands

```


# Start all services

docker compose up -d

# Stop all services

docker compose down

# Restart specific service

docker compose restart nginx
docker compose restart app

# Reload nginx config (zero downtime)

docker compose exec nginx nginx -s reload

# View logs (real-time)

docker compose logs -f
docker compose logs -f nginx
docker compose logs -f app

# View last 100 log lines

docker compose logs --tail=100 nginx

# Check container status

docker compose ps

# Execute command in container

docker compose exec nginx sh
docker compose exec app bash

# Rebuild and restart

docker compose up -d --build

# Remove everything (DANGER!)

docker compose down -v

```

### Certificate Commands

```


# List all certificates

docker compose exec certbot certbot certificates

# Test renewal

docker compose run --rm certbot renew --dry-run

# Force renewal

docker compose run --rm certbot renew --force-renewal

# Revoke certificate

docker compose run --rm certbot revoke --cert-name your-domain.com

# Delete certificate

docker compose run --rm certbot delete --cert-name your-domain.com

```

### Debugging Commands

```


# Test nginx config

docker compose exec nginx nginx -t

# Check which ports are listening

docker compose exec nginx netstat -tulpn

# Test internal networking

docker compose exec nginx ping app

# Check DNS from container

docker compose exec nginx nslookup your-domain.com

# View certificate details

docker compose exec nginx openssl s_client -connect your-domain.com:443 -servername your-domain.com

```

---

## Deployment Checklist

Use this checklist for **every deployment**:

- [ ] Server prerequisites met (Docker, ports open)
- [ ] DNS A record points to server IP
- [ ] DNS propagation verified (`nslookup your-domain.com`)
- [ ] Updated `domains` array in `init-letsencrypt.sh`
- [ ] Updated `email` in `init-letsencrypt.sh`
- [ ] Set `staging=1` for initial test
- [ ] Replaced `YOUR_DOMAIN.com` in `nginx/app.conf` (3 places)
- [ ] Updated `upstream backend` to match your service name/port
- [ ] Updated service configuration in `docker-compose.yml`
- [ ] Made `init-letsencrypt.sh` executable
- [ ] Ran `./init-letsencrypt.sh` successfully
- [ ] Verified all containers running (`docker compose ps`)
- [ ] Tested HTTPS access in browser
- [ ] Set `staging=0` and re-ran for production certificate
- [ ] Verified certificate auto-renewal (`docker compose logs certbot`)
- [ ] Documented any custom configurations

---

## Security Best Practices

1. **Keep Docker updated:** `sudo apt update && sudo apt upgrade docker-ce`
2. **Use non-root user** for Docker operations
3. **Set strong firewall rules:** Only allow ports 80, 443, and SSH
4. **Regular backups:** Backup `certbot/conf` directory
5. **Monitor logs:** Check nginx and application logs regularly
6. **Update base images:** Rebuild containers quarterly
7. **Use environment variables** for sensitive data (never commit secrets)
8. **Enable automatic security updates** on the server

---

## Additional Resources

- [Docker Documentation](https://docs.docker.com/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Let's Encrypt Documentation](https://letsencrypt.org/docs/)
- [Certbot Documentation](https://eff-certbot.readthedocs.io/)

---

## Notes

- Certificates auto-renew every 60 days
- Let's Encrypt staging has no rate limits (use for testing)
- Production rate limit: 50 certificates per domain per week
- Nginx reloads every 6 hours to pick up renewed certificates
- Keep this file updated with project-specific configurations

---

**Remember:** Always test with `staging=1` first to avoid hitting rate limits!

```


***

Save the above content as `DEPLOYMENT.md` in your projects folder or create a templates repository on GitHub. This guide will save you hours on every future deployment and ensure consistent, secure HTTPS setup across all your projects.
<span style="display:none">[^1][^2][^3][^4][^5][^6][^7][^8]</span>

<div align="center">⁂</div>

[^1]: https://forums.docker.com/t/docker-compose-letsencrypt-nginx-certbot-expectations/140052

[^2]: https://github.com/JonasAlfredsson/docker-nginx-certbot

[^3]: https://eff-certbot.readthedocs.io/en/stable/using.html

[^4]: https://certbot.eff.org/instructions?ws=nginx\&os=snap

[^5]: https://www.joncom.be/projects/docker-nginx-letsencrypt-setup/

[^6]: https://dev.to/koddr/how-to-dockerize-your-static-website-with-nginx-automatic-renew-ssl-for-domain-by-certbot-and-deploy-it-to-digitalocean-4cjc

[^7]: https://forums.docker.com/t/nginx-with-docker-for-use-with-certbot/83130

[^8]: https://networktocode.com/blog/hosting-services-with-docker-and-nginx/

