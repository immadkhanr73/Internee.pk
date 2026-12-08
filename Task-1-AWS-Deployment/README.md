cat << 'EOF' > README.md
# Task 1: Internee.pk Cloud Deployment on AWS EC2

## Overview
Deployed the Internee.pk landing page onto an AWS EC2 Free Tier instance (`t2.micro` / `t3.micro`) running Ubuntu 24.04 LTS, served via Nginx, and secured with a Let's Encrypt SSL certificate.

## Architecture & Stack
- **Compute:** AWS EC2 (Ubuntu 24.04 LTS)
- **Web Server:** Nginx
- **DNS:** DuckDNS (`immad-internee-task1.duckdns.org`)
- **Security:** Let's Encrypt SSL/TLS via Certbot (HTTPS enforced) & AWS Security Groups (Ports 22, 80, 443)

## Live URL
https://immad-internee-task1.duckdns.org
EOF