# Deploy Next.js App on Ubuntu Server (VMware)

Production deployment guide for running a Next.js application on an Ubuntu Server VM using:

- **Node.js 22 LTS**
- **PM2** for process management
- **NGINX** as a reverse proxy
- **FileZilla SFTP** for uploading project files

This setup supports Next.js App Router, API routes, admin dashboards, and other Node.js-based Next.js applications.

## Architecture

```text
Internet / Browser
       |
       v
NGINX (Port 80 / 443)
       |
       v
PM2 (Process Manager)
       |
       v
Next.js Application (127.0.0.1:3000)
```

NGINX accepts incoming HTTP requests and forwards them to the Next.js application running locally on port `3000`.

---

## 1. Update Ubuntu Server

```bash
sudo apt update
sudo apt upgrade -y
```

## 2. Install Node.js and NPM

Install Node.js 22 LTS:

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install nodejs -y
```

Check installed versions:

```bash
node -v
npm -v
```

## 3. Create the project directory

```bash
sudo mkdir -p /var/www/nextjs-app
sudo chown -R "$USER":"$USER" /var/www/nextjs-app
```

## 4. Upload the Next.js project

Use FileZilla with SFTP to upload your project.

| Setting | Value |
|---|---|
| Protocol | SFTP |
| Host | Ubuntu VM IP address |
| Port | 22 |
| Username | Ubuntu username |
| Remote directory | `/var/www/nextjs-app` |

Upload the project files, including:

- `package.json`
- `package-lock.json`
- `next.config.js` or `next.config.ts`, if present
- `src/` or `app/` directory
- `public/`
- Other required project files

Do not upload `node_modules`; install dependencies on the Ubuntu server.

## 5. Install project dependencies

Navigate to the project directory:

```bash
cd /var/www/nextjs-app
```

If the project has a `package-lock.json`, install the exact locked dependencies:

```bash
npm ci
```

Otherwise:

```bash
npm install
```

## 6. Configure Next.js

Check `package.json` and ensure the scripts include:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start -H 127.0.0.1 -p 3000"
  }
}
```

Keep your existing dependencies and other scripts.

### Environment variables

Create the production environment file if your application needs one:

```bash
nano .env.production
```

Example:

```env
NODE_ENV=production
NEXT_PUBLIC_API_URL=https://your-domain.com/api
```

Replace the example URL and add the environment variables required by your application.

**Security:** Do not put private secrets in variables prefixed with `NEXT_PUBLIC_`; those values are exposed to the browser. Keep `.env.production` private and do not upload it to a public repository.

## 7. Build the Next.js application

```bash
cd /var/www/nextjs-app
npm run build
```

If the build completes successfully, test the production server:

```bash
npm start
```

Open another SSH terminal and run:

```bash
curl http://127.0.0.1:3000
```

If the application returns HTML, the Next.js server is responding.

Stop the test server with `CTRL + C` before starting it with PM2.

## 8. Install and configure PM2

Install PM2 globally:

```bash
sudo npm install -g pm2
```

Start the Next.js application:

```bash
cd /var/www/nextjs-app
pm2 start npm --name nextjs-app -- start
```

Check the process:

```bash
pm2 status
```

View application logs:

```bash
pm2 logs nextjs-app
```

Configure PM2 to start after a server reboot:

```bash
pm2 startup
```

PM2 prints an additional command. Copy and execute that command as instructed.

Save the current process list:

```bash
pm2 save
```

## 9. Install NGINX

```bash
sudo apt install nginx -y
```

Check NGINX status:

```bash
sudo systemctl status nginx
```

## 10. Configure NGINX as a reverse proxy

Create a site configuration:

```bash
sudo nano /etc/nginx/sites-available/nextjs-app
```

Add the following configuration:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name YOUR_SERVER_IP;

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

Replace `YOUR_SERVER_IP` with your Ubuntu VM IP address. For a domain deployment, use your domain name, for example:

```nginx
server_name example.com www.example.com;
```

Enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/nextjs-app /etc/nginx/sites-enabled/
```

If the default NGINX site conflicts with your configuration, disable it:

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

Test the NGINX configuration:

```bash
sudo nginx -t
```

If the test succeeds, restart and enable NGINX:

```bash
sudo systemctl restart nginx
sudo systemctl enable nginx
```

## 11. Configure the Ubuntu firewall

If UFW is enabled, allow SSH and NGINX:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw status
```

Do not expose port `3000` publicly. NGINX communicates with Next.js through `127.0.0.1:3000`.

If UFW is inactive, these rules do not enable it. Review your SSH access and firewall policy before enabling UFW remotely.

## 12. Access the application

Open a browser:

```text
http://YOUR_SERVER_IP
```

Example:

```text
http://192.168.88.130
```

For VMware LAN access, Bridged networking is often convenient because the VM can receive an IP address on the same network as your computer. Ensure the VM network and any host or router firewalls permit the connection.

For public access, configure the VM's network, router or cloud firewall, and DNS as applicable. For production domains, configure HTTPS with a valid TLS certificate.

---

## 13. Update the application

After uploading updated project files, run:

```bash
cd /var/www/nextjs-app

npm ci
npm run build

pm2 restart nextjs-app
```

Check the application:

```bash
pm2 status
pm2 logs nextjs-app
```

If environment variables change, rebuild and restart the application so the new configuration is applied.

## 14. Useful commands

| Task | Command |
|---|---|
| Check Node.js version | `node -v` |
| Check NPM version | `npm -v` |
| Check PM2 processes | `pm2 status` |
| View Next.js logs | `pm2 logs nextjs-app` |
| Restart Next.js | `pm2 restart nextjs-app` |
| Stop Next.js | `pm2 stop nextjs-app` |
| Start Next.js | `pm2 start nextjs-app` |
| Check NGINX status | `sudo systemctl status nginx` |
| Restart NGINX | `sudo systemctl restart nginx` |
| Test NGINX config | `sudo nginx -t` |
| View NGINX service logs | `sudo journalctl -u nginx -n 50 --no-pager` |
| Check port 80 | `sudo ss -tulpn \| grep ':80'` |
| Check port 3000 | `sudo ss -tulpn \| grep ':3000'` |
| Test Next.js locally | `curl -I http://127.0.0.1:3000` |

## 15. Troubleshooting

### NGINX returns 502 Bad Gateway

Check whether Next.js is running:

```bash
pm2 status
pm2 logs nextjs-app
```

Check whether port 3000 is listening:

```bash
sudo ss -tulpn | grep ':3000'
```

Test the application directly:

```bash
curl -I http://127.0.0.1:3000
```

### Port 80 is already in use

Check which service is using port 80:

```bash
sudo ss -tulpn | grep ':80'
```

If Apache is using port 80 and you intend to use NGINX instead, stop Apache:

```bash
sudo systemctl stop apache2
sudo systemctl disable apache2
```

Only one service can listen on the same IP address and port.

### NGINX configuration error

```bash
sudo nginx -t
sudo journalctl -u nginx -n 50 --no-pager
```

Correct any reported configuration errors before restarting NGINX.

### Next.js build error

```bash
cd /var/www/nextjs-app
npm ci
npm run build
```

Check the build output for missing environment variables, dependencies, TypeScript errors, or application errors.

---

## Deployment checklist

- [ ] Ubuntu packages updated
- [ ] Node.js and NPM installed
- [ ] Next.js project uploaded
- [ ] Dependencies installed
- [ ] Production environment variables configured
- [ ] Next.js production build successful
- [ ] Application running under PM2
- [ ] PM2 startup configured and process list saved
- [ ] NGINX reverse proxy configured
- [ ] NGINX configuration test successful
- [ ] Firewall and VMware network access configured
- [ ] Application accessible through browser
- [ ] HTTPS configured for public production domain

## Notes

- Next.js runs internally on `127.0.0.1:3000`.
- NGINX handles incoming HTTP requests on port `80`.
- PM2 keeps the Next.js process running and can restore it after a reboot.
- Keep environment files and private credentials secure.
- This guide assumes a standard Next.js Node.js production server using `next start`. Applications configured for static export or a custom server may need a different deployment method.
