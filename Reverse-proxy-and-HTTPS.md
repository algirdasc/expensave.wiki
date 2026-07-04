# Reverse proxy and HTTPS

Use a reverse proxy when you want:
- HTTPS certificates
- Nice URL (without `:18000`)
- Better security headers and routing

By default, Expensave app runs on:
- `http://localhost:18000`

---

## Option 1 — Nginx

### Basic site config

Create file:

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:18000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable site and reload Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/expensave /etc/nginx/sites-enabled/expensave
sudo nginx -t
sudo systemctl reload nginx
```

### Add HTTPS (Let's Encrypt)

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d your-domain.com
```

---

## Option 2 — Caddy

Caddy auto-manages HTTPS by default.

Caddyfile:

```caddy
your-domain.com {
    reverse_proxy 127.0.0.1:18000
}
```

Reload Caddy:

```bash
sudo systemctl reload caddy
```

---

## Firewall

If using UFW:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

---

## Verify

- Open `https://your-domain.com`
- Login screen should load
- Browser should show valid TLS certificate
