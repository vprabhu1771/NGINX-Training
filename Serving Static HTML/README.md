```
https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview
```

## Installing Nginx
```bash
sudo apt update
sudo apt install nginx
```

```
http://localhost
```

## Creating our own website

Default page is placed in /var/www/html/ location. You can place your static pages here, or use virtual host and place it other location.

Virtual host is a method of hosting multiple domain names on the same server.

Let’s create simple HTML page in `/var/www/tutorial/` (it can be anything you want). Create `index.html` file in this location.

```bash
cd /var/www
sudo mkdir tutorial
cd tutorial
sudo "${EDITOR:-vi}" index.html
```

Paste the following to the `index.html` file:
```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <title>Hello, Nginx!</title>
</head>
<body>
    <h1>Hello, Nginx!</h1>
    <p>We have just configured our Nginx web server on Ubuntu Server!</p>
</body>
</html>
```

Save this file. In next step we are going to set up virtual host to make Nginx use pages from this location.

## 4. Setting up virtual host

To set up virtual host, we need to create file in `/etc/nginx/sites-enabled/` directory.

For this tutorial, we will make our site available on 81 port, not the standard 80 port. You can change it if you would like to.

```bash
cd /etc/nginx/sites-enabled
```

```
sudo nano tutorial
```

```
sudo "${EDITOR:-vi}" tutorial
```

```
server {
       listen 80;
       listen [::]:80;

       server_name _;

       root /var/www/tutorial;
       index index.html;

       location / {
               try_files $uri $uri/ =404;
       }
}
```

`root` is a directory where we have placed our `.html` file. index is used to specify file available when visiting root directory of site. `server_name` can be anything you want, because you aren’t pointing it to any real domain by now.

# 5. Activating virtual host and testing results

To make our site working, simply restart Nginx service.

```bash
sudo service nginx restart
```


```
curl -I http://localhost:82/
```

```
curl -I http://192.168.98.131:82/
```
