Here is your content formatted as a `README.md` file.

# Apache2 & NGINX Setup on Ubuntu 24.04

Successfully configured Apache2 and NGINX to run simultaneously on Ubuntu 24.04 using separate ports.

## 1. Final Server Configuration

| Web Server | Port | Index File                | Status  |
| ---------- | ---- | ------------------------- | ------- |
| Apache2    | 80   | `index.html`              | Working |
| NGINX      | 8081 | `index.nginx-debian.html` | Working |

## 2. NGINX Configuration

Open the default NGINX configuration:

```
sudo nano /etc/nginx/sites-available/default
```

Update the configuration:

```
server {
    listen 8081 default_server;
    listen [::]:8081 default_server;

    root /var/www/html;

    index index.nginx-debian.html;

    server_name _;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Why Did It Work?

Initially, NGINX was configured with:

```
index index.html index.htm index.nginx-debian.html;
```

Since Apache2 and NGINX were using the same document root (`/var/www/html`), NGINX served Apache2's `index.html` file.

Changed it to:

```
index index.nginx-debian.html;
```

Now NGINX serves its own welcome page independently.

## 3. Test NGINX Configuration

Check the configuration:

```
sudo nginx -t
```

Restart or reload NGINX:

```
sudo systemctl reload nginx
```

Check NGINX status:

```
sudo systemctl status nginx
```

## 4. Access Both Web Servers

**Apache2:**

```
http://127.0.0.1
```

**NGINX:**

```
http://127.0.0.1:8081
```

For remote access, replace `127.0.0.1` with your VPS IP address.

## 5. Verify Running Ports

Execute:

```
sudo ss -tulpn | grep -E ':80|:8081'
```

Expected configuration:

```
Apache2  -> Port 80
NGINX    -> Port 8081
```

## 6. Recommended Directory Structure

For future website hosting, use separate document roots:

```
/var/www/
│
├── html/
│   └── Apache2 websites
│
├── nginx/
│   └── NGINX websites
│
└── nextjs/
    └── Next.js applications
```

## 7. Final Result

Both web servers are running independently without port conflicts.

- Apache2 handles websites on port **80**.
- NGINX handles websites on port **8081**.
- Both services can run simultaneously.
- NGINX can later be configured for virtual hosts, reverse proxy and Next.js applications.

**Configuration successfully completed on Ubuntu 24.04 LTS.**
