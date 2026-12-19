To completely uninstall **NGINX from Ubuntu 24.04 LTS**, follow these steps.

### **1. Stop and disable NGINX**

```
sudo systemctl stop nginx
sudo systemctl disable nginx
```

### **2. Remove NGINX packages**

```
sudo apt purge nginx nginx-common nginx-core nginx-full nginx-light nginx-extras -y
```

### **3. Remove unused dependencies**

```
sudo apt autoremove --purge -y
sudo apt autoclean
```

### **4. Delete NGINX configuration and log files**

```
sudo rm -rf /etc/nginx
sudo rm -rf /var/log/nginx
sudo rm -rf /var/cache/nginx
sudo rm -rf /var/lib/nginx
```

### **5. Verify NGINX is uninstalled**

```
nginx -v
```

Expected output:

```
Command 'nginx' not found
```

Check port 80:

```
sudo ss -tulpn | grep ':80'
```

If there is no output, nothing is listening on port 80.

### **6. Refresh systemd**

```
sudo systemctl daemon-reload
sudo systemctl reset-failed
```

NGINX removed

**Note:** This removes NGINX and its configuration files. It does not remove Apache, PostgreSQL, pgAdmin, Node.js, or your website project files.
