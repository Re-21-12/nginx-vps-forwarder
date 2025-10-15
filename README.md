# nginx-vps-forwarder

# -----------------------------
# HTTP → HTTPS (redirección)
# -----------------------------
server {
    if ($host = portainer.corazondeseda.lat) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80;
    listen [::]:80;
    server_name corazondeseda.lat www.corazondeseda.lat auth.corazondeseda.lat portainer.corazondeseda.lat;

    location / {
        return 301 https://$host$request_uri;
    }


}

# -----------------------------
# FRONTEND Angular (principal)
# -----------------------------
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name corazondeseda.lat www.corazondeseda.lat;

    ssl_certificate /etc/letsencrypt/live/corazondeseda.lat/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/corazondeseda.lat/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location / {
        proxy_pass http://localhost:4200;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /api/ {
        rewrite ^/api(/.*)$ $1 break;
        proxy_pass http://localhost:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /ws/ {
        proxy_pass http://localhost:5000;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}

# -----------------------------
# KEYCLOAK en subdominio
# -----------------------------
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name auth.corazondeseda.lat;

    ssl_certificate /etc/letsencrypt/live/auth.corazondeseda.lat/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/auth.corazondeseda.lat/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}

# -----------------------------
# PORTAINER en subdominio
# -----------------------------
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name portainer.corazondeseda.lat;

    location / {
        proxy_pass http://localhost:9000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
    }

    ssl_certificate /etc/letsencrypt/live/portainer.corazondeseda.lat/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/portainer.corazondeseda.lat/privkey.pem; # managed by Certbot
}
