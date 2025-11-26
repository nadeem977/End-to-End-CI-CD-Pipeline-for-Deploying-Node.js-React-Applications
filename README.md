# 🚀 CI/CD Deployment Guide for Node.js / React.js Using GitHub Actions + AWS EC2 + Nginx

This guide explains how to configure a complete **CI/CD pipeline** to automatically deploy Node.js / React.js applications on an **AWS EC2 instance** using **GitHub Actions self-hosted runner**, **PM2**, **Nginx**, and **SSL**.

---

## Table of Contents
1. [Create AWS EC2 Instance](#1-create-aws-ec2-instance)
2. [Configure GitHub Self-Hosted Runner](#2-configure-github-self-hosted-runner)
3. [Install & Configure Runner](#3-install--configure-runner)
4. [Install Runner as a Service](#4-install-runner-as-a-service)
5. [Add Deployment Secrets in GitHub](#5-add-deployment-secrets-in-github)
6. [Add GitHub Actions Workflow](#6-add-github-actions-workflow)
7. [Verify GitHub Action Run](#7-verify-github-action-run)
8. [Install Node.js & PM2 on EC2](#8-install-nodejs--pm2-on-ec2)
9. [Install & Configure Nginx](#9-install--configure-nginx)
10. [Add SSL (HTTPS) Using Certbot](#10-add-ssl-https-using-certbot)
11. [Deployment Completed](#11-deployment-completed)

---

## 1. Create AWS EC2 Instance
1. Go to AWS console.  
2. Create an **Ubuntu** EC2 instance.  
3. Open inbound ports:  
   - **22** (SSH)  
   - **80** (HTTP)  
   - **443** (HTTPS)  
4. SSH into your instance:

```bash
ssh -i your-key.pem ubuntu@your-ec2-ip
2. Configure GitHub Self-Hosted Runner
Open your GitHub repository.

Go to:

nginx
 
Settings → Actions → Runners
Click New self-hosted runner.

Select your system (Linux / x64).

Copy all the commands shown and run them inside your EC2 instance.

3. Install & Configure Runner
Run all Download commands provided by GitHub.

Configure the runner:

 
./config.sh
Press Enter to accept default options for all prompts.

Skip optional commands for now.

4. Install Runner as a Service
Run:

 
sudo ./svc.sh install
sudo ./svc.sh start
Your self-hosted runner is now active.

5. Add Deployment Secrets in GitHub
Go to Settings → Secrets and variables → Actions.

Click New repository secret.

Name it PROD_ENV (or similar).

Paste your environment variable content (full .env file contents).

Save.

6. Add GitHub Actions Workflow
Create the file .github/workflows/node.js.yml and paste:

yaml
 
name: Vite CI/CD

on:
  push:
    branches: ["main"]

jobs:
  build-and-deploy:
    runs-on: self-hosted

    strategy:
      matrix:
        node-version: [22.x]

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'

      - name: Install Dependencies
        run: npm install

      - name: Create .env file
        run: |
          touch .env
          echo "${{ secrets.PROD_ENV }}" >> .env

      - name: Build Frontend
        env:
          NODE_OPTIONS: --max_old_space_size=4096
        run: npm run build
7. Verify GitHub Action Run
Go to the Actions tab in GitHub.
You should see the workflow running successfully, indicating your CI/CD pipeline is configured.

8. Install Node.js & PM2 on EC2
Install Node.js:

 
curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install nodejs -y
node --version
Clone your project:

 
git clone https://github.com/piyushgargdev-01/short-url-nodejs
Install PM2 and start your app:

 
sudo npm i -g pm2
pm2 start index
Useful PM2 commands:

 
pm2 status        # Show running apps
pm2 restart app    # Restart app
pm2 stop app       # Stop app
pm2 logs           # Stream logs
pm2 flush          # Clear logs
pm2 startup ubuntu # Enable auto-start on reboot
9. Install & Configure Nginx
Install Nginx:

 
sudo apt install nginx -y
Edit default site config:

 
sudo nano /etc/nginx/sites-available/default
Add inside the server block:

nginx
 
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    location / {
        proxy_pass http://localhost:8001; # your Node.js app port
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
Check and reload Nginx:

 
sudo nginx -t
sudo nginx -s reload
10. Add SSL (HTTPS) Using Certbot
Install Certbot:

 
sudo add-apt-repository ppa:certbot/certbot -y
sudo apt update
sudo apt install python3-certbot-nginx -y
Add SSL certificate:

 
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
Test auto-renewal:

 
sudo certbot renew --dry-run
11. Deployment Completed
Your application is now:

✅ Automatically deployed through GitHub Actions
✅ Running on PM2 (auto-restart enabled)
✅ Served with Nginx reverse proxy
✅ Secured with HTTPS (Let's Encrypt)

 
