#  Complete Nginx Setup on Mac (2026) - Install, Config, SSL 
```
https://www.youtube.com/watch?v=VrILlBBj7lc&t=3s
```

```bash
brew install nginx

which nginx

nginx -v

mkdir -p /tmp/nginx-demo/{conf,www,logs,certs}

printf '<h1>Nginx Works</h1>' > www/index.html

cat conf/nginx.conf

nginx -t -p /tmp/nginx-demo/ -c conf/nginx.conf

openssl req -x509 -nodes -days 7 -newkey rsa:2048

nginx -t -p /tmp/nginx-demo/ -c conf/nginx.conf

curl -I http:/127.0.0.1:8088

curl -kI http:/127.0.0.1:8443

nginx -p /tmp/nginx-demo/ -c conf/nginx.conf -s stop
```

#  Step by Step Guide to Installing and Configuring Nginx on Mac OS for Web Development 
```
https://www.youtube.com/watch?v=_YpQRklYiGs
```

```bash
brew services start nginx
brew services stop nginx
brew services restart nginx

/opt/homebrew/etc/nginx/nginx.conf

cd /opt/homebrew/etc/nginx

code nginx.conf


```
