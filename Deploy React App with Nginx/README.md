##  Deploy React app in Prod using Nginx 
```
https://www.youtube.com/watch?v=38KyoMOhMjw&t=104s
```

```bash
/etc/nginx/sites-enabled
```

```bash
cd /etc/nginx/sites-available
```

```bash
sudo cp default reactapp
```
# OR
```bash
sudo nano reactapp
```

```
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name _;

    root /var/www/html/my_app/dist;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
  }
```

```bash
sudo ln -s /etc/nginx/sites-available/reactapp /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```
