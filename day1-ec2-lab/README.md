# EC2 Nginx Hello World Lab

This repository contains everything you need to launch an AWS EC2 instance, install nginx, and host a simple “Hello World” webpage.

---

## What You’ll Learn

- How to launch an EC2 instance via AWS Console and CLI
- How to connect to your instance using SSH
- How to install and configure nginx on Amazon Linux 2
- How to serve a simple static website
- How to manage security groups for HTTP access

---

## Repo Structure

```
day1-ec2-lab/
│
├── README.md          # This file
├── hello.html         # Simple Hello World webpage
├── cli-commands.txt   # Useful AWS CLI and setup commands
├── screenshots/       # Store your lab screenshots here
└── .gitignore         # Ignores sensitive files
```

---

## Steps to Deploy

1. **Launch an EC2 instance**

   - Use Amazon Linux 2 AMI (t2.micro for free tier)
   - Configure security group to allow SSH (port 22) and HTTP (port 80) inbound traffic

2. **Connect via SSH**

   ```bash
   ssh -i your-keypair.pem ec2-user@<your-ec2-public-ip>
   ```

3. **Install nginx**

   ```bash
   sudo yum update -y
   sudo amazon-linux-extras enable nginx1
   sudo yum install nginx -y
   ```

4. **Start and enable nginx**

   ```bash
   sudo systemctl start nginx
   sudo systemctl enable nginx
   ```

5. **Deploy your “Hello World” page**

   ```bash
   sudo mv hello.html /usr/share/nginx/html/index.html
   sudo systemctl restart nginx
   ```

6. **Verify in browser**
   Open `http://<your-ec2-public-ip>` and you should see your Hello World page!

---

## Cleanup

- When finished, terminate your EC2 instance in the AWS Console to avoid charges.

---

## Troubleshooting Tips

- Check security group settings if you can’t access port 80
- Make sure nginx is running: `sudo systemctl status nginx`
- Verify no firewall rules block port 80

---
