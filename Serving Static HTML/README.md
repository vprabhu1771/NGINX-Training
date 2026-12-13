Nginx supports serving static HTML files natively and is one of the fastest, most lightweight web servers for hosting static websites.

## Basic Configuration Example

To serve static HTML, CSS, and JavaScript files, configure a server block in your Nginx configuration file (typically found at `/etc/nginx/sites-available/default` or `/etc/nginx/conf.d/default.conf`)

```
server {
    listen 80;
    server_name example.com www.example.com;

    # Directory containing your HTML files
    root /var/www/example.com/html;
    
    # Default file to serve when a directory is requested
    index index.html index.htm;

    location / {
        # Check for the exact file, then directory, else return 404
        try_files $uri $uri/ =404;
    }
}
```

# Key Setup Steps
- Place your files. Upload your `index.html` and related assets (CSS, JS, images) into the directory specified in the `root` directive (e.g., `/var/www/example.com/html`).
- Set permissions. Ensure the Nginx user (usually `www-data` or `nginx`) has read access to the files and execute access to the folders (e.g., `chmod -R 755 /var/www/example.com`).
- Test and reload. Validate your configuration syntax with `sudo nginx -t`, then apply the changes using `sudo systemctl reload nginx`.
