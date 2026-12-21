Your NGINX configuration is correct for hosting the same website (`/var/www/tutorial`) on **both port 80 and port 82**.

### **1. NGINX configuration**

Create or edit:

```
sudo nano /etc/nginx/sites-available/tutorial
```

Paste your configuration:

```
server {
    listen 80;
    listen [::]:80;

    server_name _;

    root /var/www/tutorial;
    index index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }
}

server {
    listen 82;
    listen [::]:82;

    server_name _;

    root /var/www/tutorial;
    index index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### **2. Enable website**

```
sudo ln -s /etc/nginx/sites-available/tutorial /etc/nginx/sites-enabled/tutorial
```

If the link already exists, skip this command.

### **3. Disable default NGINX website**

```
sudo rm -f /etc/nginx/sites-enabled/default
```

### **4. Check website files**

```
ls -la /var/www/tutorial
```

Make sure `index.html` exists.

Set permissions:

```
sudo chown -R www-data:www-data /var/www/tutorial
sudo chmod -R 755 /var/www/tutorial
```

### **5. Test and restart NGINX**

```
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl enable nginx
```

### **6. Allow firewall ports**

```
sudo ufw allow 80/tcp
sudo ufw allow 82/tcp
sudo ufw reload
sudo ufw status
```

### **7. Access your website**

**Port 80 – Default website**

[http://192.168.98.131/](http://192.168.98.131/?utm_source=chatgpt.com)

**Port 82 – Same website**

[http://192.168.98.131:82/](http://192.168.98.131:82/?utm_source=chatgpt.com)

### **8. Verify listening ports**

```
sudo ss -tulpn | grep nginx
```

Expected:

```
0.0.0.0:80
0.0.0.0:82
[::]:80
[::]:82
```

**Important:** Both URLs will display the same `/var/www/tutorial/index.html` website. If port 80 still displays the NGINX welcome page, check whether another enabled server configuration is taking priority.
