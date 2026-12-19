Excellent! Your issue is resolved. Both web servers are now working separately.
Successfully configured
Final server configuration
Web Server	Port	Index file	Status
Apache2	80	index.html	Working
NGINX	8081	index.nginx-debian.html	Working
Why did it work?
You changed:
index index.html index.htm index.nginx-debian.html;


To:
index index.nginx-debian.html;


Previously, NGINX was serving Apache's index.html from the shared /var/www/html directory.

Now NGINX serves its own welcome page.
Access both servers
- Apache2: http://127.0.0.1
- NGINX: http://127.0.0.1:8081
Recommended directory structure
For future website hosting, keep separate document roots:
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


Next step: You can now configure NGINX virtual hosts for multiple domains and run your Next.js applications without disturbing Apache2.
