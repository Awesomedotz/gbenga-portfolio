# Gbenga Samuel: Portfolio Website on AWS

**Module 03 | Cloud Services & Web App Deployment | Level: Beginner**

A personal portfolio website for a graphic and product designer, hand-coded in HTML, CSS and JavaScript and deployed on an AWS EC2 server running Nginx.

**Live website:** http://18.208.190.250

## Overview

The site has two pages in a space-themed design:

- **Home** (`mypage.html`): hero, about me, skills, projects and contact
- **Work** (`Work.html`): galleries of Figma product design and branding/logo work, plus an experience timeline

The goal of the module was to take an application from code to a live web app: Application Code, Cloud Compute, Networking, Live Web Application.

## Architecture

```
Visitor's browser
      |
 (HTTP, port 80)
      v
+--------------------------------------------+
| AWS Cloud, Region: us-east-1 (N. Virginia) |
|                                            |
|  Security group                            |
|    - HTTP 80 open to visitors              |
|    - SSH 22 for administration             |
|        |                                   |
|        v                                   |
|  EC2 instance: Ubuntu Server               |
|    - Nginx serves files from /var/www/html |
|    - Code pulled from GitHub with git      |
+--------------------------------------------+
```

## Tech used

- **Frontend:** HTML, CSS, JavaScript (no frameworks)
- **Cloud provider:** AWS (EC2, security groups, CloudWatch, Service Quotas, Budgets)
- **OS and web server:** Ubuntu Server, Nginx
- **Source control:** Git and GitHub

## Deployment steps

### 1. Application code

The site was built and tested locally in VS Code, then uploaded to this GitHub repository together with an `images` folder.

### 2. Cloud compute

Launched an EC2 instance named `gbenga-portfolio-server` with:

- Ubuntu Server (free tier eligible image)
- A free-tier eligible instance type
- The default 8 GiB root volume (no extra file systems)
- An existing key pair
- Auto-assign public IP enabled

### 3. Networking

Created a security group with:

| Type | Port | Source | Why |
|---|---|---|---|
| HTTP | 80 | Anywhere (0.0.0.0/0) | So visitors can open the website |
| SSH | 22 | Anywhere during setup | Needed for the browser-based EC2 Instance Connect |

> Security note: SSH open to the world is only acceptable for a short exercise. In a real deployment, restrict SSH to your own IP.

### 4. Install and deploy

Connected with EC2 Instance Connect and ran:

```
sudo apt update
sudo apt install nginx git -y
git clone https://github.com/Awesomedotz/gbenga-portfolio.git
cd gbenga-portfolio
sudo cp mypage.html /var/www/html/mypage.html
sudo cp mypage.html /var/www/html/index.html
sudo cp Work.html /var/www/html/Work.html
sudo cp Work.html /var/www/html/work.html
sudo cp -r images /var/www/html/
```

Nginx serves `index.html` when someone opens the plain server address, so the home page is also copied under that name.

### 5. Live web application

Opened `http://18.208.190.250` in a browser. The portfolio loaded, the Work page and its images displayed, and the navigation links worked.

## Logging, monitoring and quotas

| Area | What I did |
|---|---|
| Application logging | Read the Nginx access log with `sudo tail -n 10 /var/log/nginx/access.log`. My visits appeared with status code 200, and the error log stayed quiet. |
| Monitoring | Used the CloudWatch graphs on the instance's Monitoring tab. CPU showed small bumps matching my own visits to the site. |
| Cost safety | Created an AWS Budgets **zero spend** budget with an email alert. |
| Resource quotas | Checked Service Quotas for EC2. Running On-Demand Standard instances: the applied account-level quota is 32 vCPUs, compared with the AWS default of 5. |

## Secrets and configuration

This site is static, so it needs no passwords, API keys or database credentials. No secrets are stored in this repository, and the private key (`.pem` file) is never committed. For apps that do need secrets, the rule is to keep them in environment variables or a secrets manager such as AWS Secrets Manager, and to list files like `.env` in `.gitignore`.

## Services explored

- **Used:** EC2 (compute), VPC and security groups (networking), CloudWatch (monitoring), Service Quotas, Budgets
- **Studied but not needed for this project:** S3 (object storage), RDS (managed databases), IAM policies. The portfolio is static and its images are served directly from the server.

## Screenshots

| Screenshot | File |
|---|---|
| Live website in the browser | `screenshots/01-live-site.png` |
| Work page with images | `screenshots/02-work-page.png` |
| EC2 instance running | `screenshots/03-instance-running.png` |
| Security group rules | `screenshots/04-security-group.png` |
| Nginx access log | `screenshots/05-access-log.png` |
| CloudWatch monitoring graphs | `screenshots/06-monitoring.png` |
| Service Quotas | `screenshots/07-quotas.png` |

## Challenges and fixes

| Problem | Cause | Fix |
|---|---|---|
| `cd: too many arguments` and `cp: target is not a directory` | Several pasted commands ran together as one line | Pasted and ran each command separately |
| Risk of broken links on the server | Linux file names are case sensitive, and the file is `Work.html` while a link may say `work.html` | Copied the page under both names |
| Visitors saw the default Nginx page | Nginx looks for `index.html`, but the home page was `mypage.html` | Also copied `mypage.html` to `index.html` |

## Key learnings

- A web app goes live through a chain: code, compute, networking, then a public address.
- Linux file names are case sensitive, and a web server has default file names it looks for.
- Logs show what the server is really doing, and the status code tells you if a request worked.
- CloudWatch graphs, budgets and quotas keep a deployment visible and under control.
- Keep secrets out of code and out of GitHub.

## Cleanup

When the module is accepted, terminate the EC2 instance from the EC2 console (Instance state, then Terminate) so it cannot keep running or cost money.

## Contact

awesomedotisreal@gmail.com
