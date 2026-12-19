```
https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview
```

# **NGINX Setup on Ubuntu 24.04 LTS**

NGINX is a high-performance web server and reverse proxy. You can use it to host:

- Next.js applications (Node.js)
- Laravel / PHP applications
- React applications
- Static HTML websites
- Multiple domains and subdomains
- SSL certificates using Let's Encrypt
- PostgreSQL / pgAdmin web applications (through a secured reverse proxy)

Below is a step-by-step setup for your Ubuntu 24.04 LTS VPS.

## **1. Update Ubuntu**

```
sudo apt update
sudo apt upgrade -y
```

## **2. Install NGINX**

```
sudo apt install nginx -y
```

Check NGINX version:

```
nginx -v
```

Check service status:

```
sudo systemctl status nginx
```

Enable NGINX on server startup:

```
sudo systemctl enable nginx
sudo systemctl start nginx
```

## **3. Configure Firewall**

Allow HTTP and HTTPS:

```
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

Check firewall:

```
sudo ufw status
```

If you use SSH on a custom port, allow that port before enabling UFW.

## **4. Test NGINX**

Open your browser:

`http://YOUR_SERVER_IP`

You should see the default NGINX welcome page.

## **5. NGINX Configuration Structure**

Important directories:

| Directory                     | Purpose                |
| ----------------------------- | ---------------------- |
| `/etc/nginx/nginx.conf`       | Main configuration     |
| `/etc/nginx/sites-available/` | Website configurations |
| `/etc/nginx/sites-enabled/`   | Enabled websites       |
| `/var/www/`                   | Website project files  |
| `/var/log/nginx/`             | Access and error logs  |

## **6. Create Your First Website**

Create a website directory:

```
sudo mkdir -p /var/www/example.com
```

Create an HTML file:

```
sudo nano /var/www/example.com/index.html
```

Add:

```
<!DOCTYPE html>
<html>
<head>
    <title>My Ubuntu Server</title>
</head>
<body>
    <h1>NGINX Successfully Installed!</h1>
</body>
</html>
```

Set permissions:

```
sudo chown -R www-data:www-data /var/www/example.com
sudo chmod -R 755 /var/www/example.com
```

## **7. Create NGINX Virtual Host**

```
sudo nano /etc/nginx/sites-available/example.com
```

Add:

```
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    root /var/www/example.com;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/example_access.log;
    error_log /var/log/nginx/example_error.log;
}
```

Enable the website:

```
sudo ln -s /etc/nginx/sites-available/example.com \
/etc/nginx/sites-enabled/
```

Test configuration:

```
sudo nginx -t
```

Reload NGINX:

```
sudo systemctl reload nginx
```

Point your domain's DNS A records to your VPS IP address.

## **8. Install SSL Certificate (HTTPS)**

Install Certbot:

```
sudo apt install certbot python3-certbot-nginx -y
```

Generate SSL certificate:

```
sudo certbot --nginx -d example.com -d www.example.com
```

Follow the prompts and select HTTPS redirection.

Test automatic renewal:

```
sudo certbot renew --dry-run
```

Your website should now work at:

`https://example.com`

## **9. Configure NGINX for Next.js**

Since you are deploying Next.js applications on your VPS, you can use NGINX as a reverse proxy.

Assume:

- Next.js application port: `3000`
- Application directory: `/var/www/my-nextjs-app`
- Domain: `app.example.com`

Create configuration:

```
sudo nano /etc/nginx/sites-available/app.example.com
```

Add:

```
server {
    listen 80;
    server_name app.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Enable:

```
sudo ln -s /etc/nginx/sites-available/app.example.com \
/etc/nginx/sites-enabled/
```

Test and reload:

```
sudo nginx -t
sudo systemctl reload nginx
```

Make sure your Next.js application is running on port 3000.

For production, use PM2 to keep it running:

```
sudo npm install -g pm2
pm2 start npm --name "nextjs-app" -- start
pm2 save
pm2 startup
```

Run the command printed by `pm2 startup` to enable startup after reboot.

## **10. Useful NGINX Commands**

| Command                                 | Purpose              |
| --------------------------------------- | -------------------- |
| `sudo nginx -t`                         | Test configuration   |
| `sudo systemctl start nginx`            | Start NGINX          |
| `sudo systemctl stop nginx`             | Stop NGINX           |
| `sudo systemctl restart nginx`          | Restart NGINX        |
| `sudo systemctl reload nginx`           | Reload configuration |
| `sudo systemctl status nginx`           | Check status         |
| `sudo journalctl -u nginx -f`           | Monitor service logs |
| `sudo tail -f /var/log/nginx/error.log` | Monitor errors       |

## **11. Recommended VPS Architecture**

For hosting multiple applications on your Ubuntu VPS:

**Internet / Domain DNS**

Multiple domains and subdomains

**NGINX Reverse Proxy**

HTTP / HTTPS · SSL · Routing

**Next.js**

Port 3000

**Laravel**

PHP-FPM

**pgAdmin**

Port 5050

**Other Apps**

Custom ports

**PostgreSQL / MySQL Database**

## **What would you like to configure next?**

**NGINX deployment setup**

Next.js application with PM2 and NGINX

Laravel application with PHP-FPM and NGINX

Multiple domains and subdomains

SSL / HTTPS configuration

Secure pgAdmin reverse proxy

Complete VPS hosting setup

Domain name (optional)

Ubuntu version

Ubuntu 24.04 LTSContinue setup
