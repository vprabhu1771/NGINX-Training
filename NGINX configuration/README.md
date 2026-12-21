The timeout on `http://192.168.98.131:82/` usually means **NGINX is not listening on port 82**, or the Ubuntu firewall is blocking that port.

Let's troubleshoot step by step.

## **1. Check NGINX configuration**

Open your NGINX configuration:

```
sudo nano /etc/nginx/sites-available/default
```

Add or update:

```
server {
    listen 82;
    listen [::]:82;

    server_name _;

    root /var/www/tutorial;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Save the file.

## **2. Test NGINX configuration**

```
sudo nginx -t
```

Expected:

```
syntax is ok
test is successful
```

Restart NGINX:

```
sudo systemctl restart nginx
sudo systemctl status nginx
```

## **3. Check whether port 82 is listening**

Run:

```
sudo ss -tulpn | grep ':82'
```

Expected:

```
tcp LISTEN 0 511 0.0.0.0:82 0.0.0.0:* users:(("nginx"...))
```

If nothing appears, NGINX is not listening on port 82.

## **4. Allow port 82 in Ubuntu firewall**

Check firewall:

```
sudo ufw status
```

If UFW is active:

```
sudo ufw allow 82/tcp
sudo ufw reload
```

## **5. Check your HTML file**

```
ls -la /var/www/tutorial/
```

Make sure `index.html` exists.

Set permissions:

```
sudo chmod -R 755 /var/www/tutorial
sudo chown -R www-data:www-data /var/www/tutorial
```

## **6. Test from Ubuntu itself**

```
curl -I http://localhost:82/
```

Expected:

```
HTTP/1.1 200 OK
Server: nginx
```

## **7. Test from Windows**

Open Windows CMD:

```
ping 192.168.98.131
```

Then:

```
Test-NetConnection 192.168.98.131 -Port 82
```

Expected:

```
TcpTestSucceeded : True
```

## **Send me these 3 command outputs**

Run the following commands on your Ubuntu VMware machine:

```
sudo ss -tulpn | grep -E ':81|:82'
```

```
sudo nginx -T | grep -E 'listen|server_name|root'
```

```
sudo ufw status
```

With these outputs, I can identify why port 82 is timing out and give you the exact fix.
