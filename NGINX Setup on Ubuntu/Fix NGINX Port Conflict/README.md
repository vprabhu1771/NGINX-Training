Your NGINX error is:

```
bind() to 0.0.0.0:80 failed (98: Address already in use)
bind() to [::]:80 failed (98: Address already in use)
```

**Reason:** Port 80 is already being used by another service or an existing NGINX process. NGINX cannot start because the port is occupied.

Let's fix it step by step.

## **Step 1: Identify which application uses port 80**

Run:

```
sudo ss -tulpn | grep ':80'
```

Or:

```
sudo lsof -i :80
```

You may see something like:

```
COMMAND   PID   USER   FD   TYPE   DEVICE
apache2  1234   root   4u   IPv4   TCP *:80
```

## **Step 2: Stop the conflicting service**

If the result shows Apache:

```
sudo systemctl stop apache2
sudo systemctl disable apache2
```

If another NGINX process is already running:

```
sudo pkill nginx
```

If it shows another service, identify it before stopping it.

## **Step 3: Test NGINX configuration**

```
sudo nginx -t
```

Expected output:

```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

## **Step 4: Start NGINX**

```
sudo systemctl restart nginx
```

Check status:

```
sudo systemctl status nginx
```

Expected status: Active (running)

## **Step 5: Verify port 80**

```
sudo ss -tulpn | grep ':80'
```

You should now see NGINX listening on port 80.

## **If the problem continues**

Run these three commands and share the output:

```
sudo ss -tulpn | grep -E ':80|:443'
```

```
sudo systemctl status apache2 --no-pager
```

```
sudo ps aux | grep nginx
```

I can identify exactly which process is occupying port 80 and give you the correct fix without disturbing your existing website or Next.js reverse-proxy configuration.
