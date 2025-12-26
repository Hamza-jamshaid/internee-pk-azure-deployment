# Deployment Steps – Internee.pk Cloud Project

## 1. Cloud Platform
Microsoft Azure Virtual Machine was used as the hosting platform.

## 2. Virtual Machine Setup
- OS: Ubuntu 22.04 LTS
- Instance Type: Standard D2s v3
- Authentication: SSH Key

## 3. Web Server Configuration
- Installed Nginx web server
- Configured custom server block
- Opened HTTP (80) port via Azure NSG

## 4. Website Deployment
- Website files placed in `/var/www/internee.pk`
- Nginx configured to serve content

## 5. HTTPS Configuration
- Free DNS provider (DuckDNS) used
- Let’s Encrypt SSL installed via Certbot
- HTTP traffic redirected to HTTPS

## 6. Testing
- Website tested using DucksDNS domain
- HTTPS verified successfully
