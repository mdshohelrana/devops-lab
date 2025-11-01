# NGINX Performance Tuning & Configuration Notes

> **Author:** Shohel Rana  
> **Repository:** [devops-lab](https://github.com/mdshohelrana/devops-lab)  
> **Last Updated:** 2025  
> **NGINX Version:** Latest (1.25+)

---

## 📋 Table of Contents

1. [Performance Overview](#performance-overview)
2. [Installation & Setup](#installation--setup)
3. [Core Configuration](#core-configuration)
4. [Performance Optimizations](#performance-optimizations)
5. [Security Configuration](#security-configuration)
6. [Modern Features](#modern-features)
7. [System-Level Tuning](#system-level-tuning)
8. [Quick Reference](#quick-reference)
9. [Resources](#resources)

---

## Performance Overview

### Expected Performance Metrics

- **Clustered:** 400K-500K requests/second
- **Non-clustered:** 50K-80K requests/second (with ~30% CPU load)
- **Test Environment:** 2x Intel Xeon with HyperThreading

> ⚠️ **Warning:** Configuration examples are for testing environments. Adjust values for production based on your hardware and workload.

---

## Installation & Setup

### Install NGINX

```bash
# Debian/Ubuntu
apt update && apt install nginx

# CentOS/RHEL/Rocky Linux
yum install nginx
# or (newer versions)
dnf install nginx

# Verify installation
nginx -v
```

### Package Sources

- [Stable version (deb/rpm)](https://nginx.org/en/linux_packages.html#stable)
- [Mainline version (deb/rpm)](https://nginx.org/en/linux_packages.html#mainline)

### Configuration Location

- Main config: `/etc/nginx/nginx.conf`
- Site configs: `/etc/nginx/sites-available/` (Debian/Ubuntu)
- Site configs: `/etc/nginx/conf.d/` (CentOS/RHEL)

### Backup & Test

```bash
# Backup original config
cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.backup

# Test configuration
nginx -t

# Check configuration with verbose output
nginx -T

# Reload (graceful - no downtime)
nginx -s reload
# or
systemctl reload nginx

# Restart (hard restart)
systemctl restart nginx
```

---

## Core Configuration

### Complete `nginx.conf` Template

```nginx
# Main context - sets worker processes
# Auto detects CPU cores (recommended for NGINX 1.2.5+)
worker_processes auto;

# Set max file descriptors (FDs)
# Must be higher than worker_connections
worker_rlimit_nofile 100000;

# Error logging - only critical errors for performance
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

# Events block - connection processing
events {
    # Connections per worker
    # Max clients = worker_connections × worker_processes
    worker_connections 10240;
    
    # Use efficient event model (Linux)
    use epoll;
    
    # Accept multiple connections at once
    multi_accept on;
}

http {
    # Basic Settings
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    
    # Hide NGINX version
    server_tokens off;
    
    # File descriptor caching
    open_file_cache max=200000 inactive=20s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;
    
    # Logging
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';
    
    # Disable access log for performance (enable in production for monitoring)
    access_log off;
    # access_log /var/log/nginx/access.log main buffer=32k flush=2s;
    
    # Kernel-level optimizations
    sendfile on;
    sendfile_max_chunk 512k;  # Prevent worker blocking (NGINX 1.11.4+)
    tcp_nopush on;
    tcp_nodelay on;  # Enable for real-time apps (HTTP/1.1+)
    
    # Timeouts
    keepalive_timeout 65;
    keepalive_requests 10000;  # Requests per connection
    reset_timedout_connection on;
    client_body_timeout 10;
    client_header_timeout 10;
    send_timeout 10;
    
    # Buffer sizes (adjust based on request size)
    client_body_buffer_size 128k;
    client_header_buffer_size 3m;
    large_client_header_buffers 4 256k;
    client_max_body_size 100m;
    
    # Compression (Gzip)
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;  # 1-9 (6 is good balance)
    gzip_min_length 1000;
    gzip_buffers 16 8k;
    gzip_http_version 1.1;
    gzip_types
        application/atom+xml
        application/geo+json
        application/javascript
        application/x-javascript
        application/json
        application/ld+json
        application/manifest+json
        application/rdf+xml
        application/rss+xml
        application/xhtml+xml
        application/xml
        font/eot
        font/otf
        font/ttf
        image/svg+xml
        text/css
        text/javascript
        text/plain
        text/xml;
    
    # Brotli compression (if module available - NGINX 1.21.4+)
    # Requires: ngx_brotli module
    # brotli on;
    # brotli_comp_level 6;
    # brotli_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
    
    # HTTP/2 (requires SSL)
    # listen 443 ssl http2;
    
    # Thread pools (Linux only - NGINX 1.7.11+)
    # Improves performance for slow I/O operations
    # aio threads;
    # aio_write on;
    
    # Socket sharding with reuseport (Linux 3.9+)
    # listen 80 reuseport;
    # listen 443 ssl http2 reuseport;
    
    # Include additional configs
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

---

## Performance Optimizations

### 1. File Descriptor Caching

**Purpose:** Cache frequently accessed file metadata

```nginx
open_file_cache max=200000 inactive=20s;
open_file_cache_valid 30s;
open_file_cache_min_uses 2;
open_file_cache_errors on;
```

**Notes:**
- `max`: Maximum number of entries
- `inactive`: Remove unused entries after 20s
- `valid`: Revalidate entries after 30s
- `min_uses`: Cache only files accessed ≥2 times

### 2. Sendfile & TCP Optimizations

```nginx
sendfile on;                    # Kernel-level file transfer
sendfile_max_chunk 512k;        # Prevent worker blocking
tcp_nopush on;                  # Send headers with data
tcp_nodelay on;                 # Disable Nagle's algorithm
```

**When to use `tcp_nodelay`:**
- ✅ Real-time applications
- ✅ HTTP/1.1 and HTTP/2
- ✅ Small, frequent requests
- ❌ Large file downloads (keep off)

### 3. Keep-Alive Connections

```nginx
keepalive_timeout 65;
keepalive_requests 10000;
```

**Benefits:**
- Reduces TCP handshake overhead
- Better for HTTP/2 multiplexing
- Adjust timeout based on user behavior

### 4. Compression Strategies

#### Gzip (Standard)

```nginx
gzip on;
gzip_comp_level 6;  # 1=fast/low compression, 9=slow/high compression
gzip_min_length 1000;  # Only compress files >1KB
gzip_types text/css application/javascript application/json;
```

#### Brotli (Better compression - if available)

```nginx
# Requires: nginx-module-brotli or compile with --add-module
brotli on;
brotli_comp_level 6;
brotli_types text/plain text/css application/json application/javascript;
```

**Compression Levels:**
- 1-3: Fast, lower compression
- 4-6: Balanced (recommended)
- 7-9: Slow, maximum compression

### 5. Thread Pools (Linux only)

**Use case:** Slow I/O operations (network storage, etc.)

```nginx
aio threads;
aio_write on;
thread_pool default threads=32 max_queue=65536;
```

**Performance:** Up to 9x improvement for slow I/O

### 6. Socket Sharding with reuseport

**Linux 3.9+ / NGINX 1.9.1+**

```nginx
listen 80 reuseport;
listen 443 ssl http2 reuseport;
```

**Benefits:**
- Reduces lock contention
- Better CPU utilization
- Lower latency under load

**Comparison:**
| Socket Type | Latency (ms) | Latency Stdev | CPU Load |
|------------|--------------|---------------|----------|
| Default | 15.65 | 26.59 | 0.3 |
| accept_mutex off | 15.59 | 26.48 | 10 |
| reuseport | 12.35 | 3.15 | 0.3 |

---

## Security Configuration

### 1. Hide Server Information

```nginx
server_tokens off;  # Hide NGINX version
more_clear_headers Server;  # Remove Server header (if headers-more module)
```

### 2. Security Headers

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "no-referrer-when-downgrade" always;
add_header Content-Security-Policy "default-src 'self' http: https: data: blob: 'unsafe-inline'" always;

# HSTS (if using HTTPS)
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

### 3. SSL/TLS Configuration (Modern)

```nginx
server {
    listen 443 ssl http2;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    # Modern TLS configuration
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers off;  # TLS 1.3 doesn't need this
    
    # OCSP stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /path/to/chain.pem;
    
    # Session caching
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    ssl_session_tickets off;  # Disable for better security
}
```

### 4. Rate Limiting (DDoS Protection)

```nginx
# Define rate limit zones
limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
limit_req_zone $binary_remote_addr zone=login:10m rate=1r/s;
limit_req_zone $binary_remote_addr zone=api:10m rate=30r/s;

# Connection limiting
limit_conn_zone $binary_remote_addr zone=conn_limit_per_ip:10m;

server {
    # General rate limiting
    limit_req zone=general burst=20 nodelay;
    limit_conn conn_limit_per_ip 20;
    
    # Specific location rate limiting
    location /login {
        limit_req zone=login burst=3 nodelay;
    }
    
    location /api/ {
        limit_req zone=api burst=50 nodelay;
    }
}
```

**Rate Limit Parameters:**
- `rate=10r/s`: 10 requests per second
- `burst=20`: Allow 20 extra requests
- `nodelay`: Don't delay, reject immediately when limit exceeded

### 5. Range Request Limiting

```nginx
# Limit range requests to prevent DoS
max_ranges 100;  # Maximum number of ranges in a request
```

---

## Modern Features

### HTTP/2 & HTTP/3

#### HTTP/2 Configuration

```nginx
server {
    listen 443 ssl http2;
    # ... SSL configuration
}
```

**Requirements:**
- SSL/TLS certificate
- NGINX 1.9.5+
- Client browser support

#### HTTP/3 (QUIC) Configuration

```nginx
# Requires: NGINX compiled with HTTP/3 support
# listen 443 quic reuseport;
# listen 443 http3;
```

**Note:** HTTP/3 support is experimental in NGINX

### Server-Sent Events (SSE)

```nginx
location /events {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
}
```

### WebSocket Support

```nginx
location /ws {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 86400;
}
```

### SSL Protocol-Based Routing

```nginx
map $ssl_preread_protocol $upstream {
    ""        ssh.example.com:22;
    "TLSv1.2" backend-v1.example.com:443;
    "TLSv1.3" backend-v2.example.com:443;
    default   backend-default.example.com:443;
}

server {
    listen 443;
    proxy_pass $upstream;
    ssl_preread on;
}
```

---

## System-Level Tuning

### Increase Open Files Limit

#### Check Current Limit

```bash
# Master process
cat /proc/$(cat /var/run/nginx.pid)/limits | grep open.files

# Worker processes
ps --ppid $(cat /var/run/nginx.pid) -o %p | sed '1d' | \
  xargs -I{} cat /proc/{}/limits | grep open.files
```

#### Method 1: Systemd (Recommended)

```bash
mkdir -p /etc/systemd/system/nginx.service.d
cat > /etc/systemd/system/nginx.service.d/override.conf <<EOF
[Service]
LimitNOFILE=65536
EOF

systemctl daemon-reload
systemctl restart nginx
```

#### Method 2: Limits.conf (Non-systemd)

```bash
# Edit /etc/security/limits.d/nginx.conf
cat > /etc/security/limits.d/nginx.conf <<EOF
nginx   soft    nofile  65536
nginx   hard    nofile  65536
EOF

# Log out and log back in, or restart system
```

#### Method 3: SELinux (if enabled)

```bash
# Allow NGINX to set file descriptor limits
setsebool -P httpd_setrlimit 1
```

### BBR Congestion Control (Linux 4.9+)

**Benefits:** Better throughput and lower latency

```bash
# Load BBR module
modprobe tcp_bbr
echo 'tcp_bbr' >> /etc/modules-load.d/bbr.conf

# Enable BBR
echo 'net.core.default_qdisc=fq' >> /etc/sysctl.d/99-bbr.conf
echo 'net.ipv4.tcp_congestion_control=bbr' >> /etc/sysctl.d/99-bbr.conf

# Apply
sysctl --system
```

**Verify:**
```bash
sysctl net.ipv4.tcp_congestion_control
# Should output: net.ipv4.tcp_congestion_control = bbr
```

### Additional Linux Tuning

```bash
# Add to /etc/sysctl.d/99-nginx.conf
cat >> /etc/sysctl.d/99-nginx.conf <<EOF
# Network optimizations
net.core.somaxconn = 65535
net.core.netdev_max_backlog = 5000
net.ipv4.tcp_max_syn_backlog = 8192
net.ipv4.tcp_fin_timeout = 30
net.ipv4.tcp_keepalive_time = 300
net.ipv4.tcp_keepalive_probes = 5
net.ipv4.tcp_keepalive_intvl = 15

# Increase available ports
net.ipv4.ip_local_port_range = 1024 65535

# SYN flood protection
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_syn_retries = 2
net.ipv4.tcp_synack_retries = 2
EOF

sysctl --system
```

---

## Quick Reference

### Configuration Testing

```bash
# Test syntax
nginx -t

# Test with full config dump
nginx -T

# Check which config file is used
nginx -V
```

### Performance Monitoring

```bash
# Real-time connection monitoring
watch -n 1 'ss -tn | grep :80 | wc -l'

# Check active connections
netstat -an | grep :80 | wc -l
ss -s  # Summary of connections

# Monitor NGINX status (if status module enabled)
curl http://localhost/nginx_status
```

### Key Directives Cheat Sheet

| Directive | Purpose | Recommended Value |
|-----------|---------|-------------------|
| `worker_processes` | CPU cores | `auto` |
| `worker_connections` | Connections per worker | `10240` |
| `worker_rlimit_nofile` | Max file descriptors | `100000` |
| `keepalive_timeout` | Keep-alive timeout | `65` |
| `keepalive_requests` | Requests per connection | `10000` |
| `gzip_comp_level` | Compression level | `6` |
| `client_max_body_size` | Max upload size | `100m` |
| `sendfile_max_chunk` | Prevent worker blocking | `512k` |

### Common Issues & Solutions

#### Issue: "too many open files"
**Solution:** Increase `worker_rlimit_nofile` and system limits

#### Issue: High CPU usage
**Solution:** Enable `sendfile`, disable `access_log`, adjust `worker_processes`

#### Issue: Slow response times
**Solution:** Enable compression, increase `keepalive_timeout`, use caching

#### Issue: SELinux blocking `setrlimit`
**Solution:** `setsebool -P httpd_setrlimit 1`

---

## Resources

### Official Documentation

- [NGINX Official Docs](https://nginx.org/en/docs/)
- [NGINX Admin Handbook](https://github.com/trimstray/nginx-admins-handbook)
- [NGINX Configuration Examples](https://github.com/h5bp/server-configs-nginx)

### Performance Guides

- [NGINX Thread Pools](https://www.nginx.com/blog/thread-pools-boost-performance-9x/)
- [Socket Sharding](https://www.nginx.com/blog/socket-sharding-nginx-release-1-9-1/)
- [Tuning NGINX](https://www.nginx.com/blog/tuning-nginx/)
- [HTTP/2 Prioritization](https://blog.cloudflare.com/http-2-prioritization-with-nginx/)

### Security Resources

- [NGINX Security Headers](https://owasp.org/www-project-secure-headers/)
- [SSL/TLS Best Practices](https://ssl-config.mozilla.org/)
- [DDoS Mitigation](https://www.nginx.com/blog/mitigating-ddos-attacks-with-nginx-and-nginx-plus/)

### Tools

- **Static Analyzer:** [Gixy](https://github.com/yandex/gixy)
- **Config Formatter:** [nginxconfig.io](https://nginxconfig.io/)
- **Config Parser:** [crossplane](https://github.com/nginxinc/crossplane)

### Load Testing Tools

```bash
# Apache Bench
ab -n 10000 -c 100 http://example.com/

# wrk
wrk -t12 -c400 -d30s http://example.com/

# tsung (for complex scenarios)
tsung start
```

---

## License

MIT License

Copyright (c) 2025 Shohel Rana

---

## Notes Format Tips

**How to use this guide:**
1. Start with **Performance Overview** to understand benchmarks
2. Follow **Installation & Setup** for basic setup
3. Copy **Core Configuration** template and customize
4. Apply **Performance Optimizations** based on your use case
5. Implement **Security Configuration** before production
6. Refer to **Quick Reference** for troubleshooting

**Production Checklist:**
- [ ] Test configuration with `nginx -t`
- [ ] Enable access logs for monitoring
- [ ] Set appropriate rate limits
- [ ] Configure SSL/TLS properly
- [ ] Enable security headers
- [ ] Test under load
- [ ] Monitor system resources
- [ ] Set up log rotation

---

**Happy Learning!** 🚀
