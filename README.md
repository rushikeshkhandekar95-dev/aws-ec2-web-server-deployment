# AWS EC2 Static Website Deployment

## Project Overview
Deployed a static website on an AWS EC2 Ubuntu server using the Nginx web server.

## Technologies Used
- AWS EC2
- Ubuntu 24.04 LTS
- Nginx
- Linux
- HTML and CSS
- Git and GitHub

## Architecture
Developer → GitHub → AWS EC2 → Ubuntu → Nginx → Website

## Implementation Steps
1. Created an AWS EC2 instance.
2. Configured SSH and HTTP security group rules.
3. Connected to Ubuntu using SSH.
4. Updated Ubuntu packages.
5. Installed and configured Nginx.
6. Created a custom HTML website.
7. Deployed the website to `/var/www/html/`.
8. Tested website accessibility using the EC2 public IP.
9. Uploaded project source code to GitHub.

## Deployment Commands

```bash
sudo apt update
sudo apt install nginx git -y
sudo systemctl enable --now nginx
sudo nginx -t
```

## Website Directory
`/var/www/html/`

## Security
- SSH access restricted to my IP address.
- HTTP access enabled for public website access.
- Private SSH keys excluded from GitHub.

## Project Outcome
Successfully hosted a custom static website on AWS EC2 using Ubuntu and Nginx.

## Future Improvements
- Configure a custom domain.
- Enable HTTPS using Let's Encrypt.
- Automate deployment using GitHub Actions.
- Configure CloudWatch monitoring.
