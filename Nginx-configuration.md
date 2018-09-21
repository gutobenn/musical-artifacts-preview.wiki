

/etc/nginx/sites-available/preview.musical-artifacts.com:
```
server {
        server_name preview.musical-artifacts.com;

        location / {
                root /home/ubuntu/musical-artifacts-preview/client/build;
                index index.html;
                try_files $uri $uri/ /index.html;
        }

        listen [::]:443 ssl ipv6only=on; # managed by Certbot
        listen 443 ssl; # managed by Certbot
        ssl_certificate /etc/letsencrypt/live/preview.musical-artifacts.com/fullchain.pem; # managed by Certbot
        ssl_certificate_key /etc/letsencrypt/live/preview.musical-artifacts.com/privkey.pem; # managed by Certbot
        include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
        ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
        if ($host = preview.musical-artifacts.com) {
                return 301 https://$host$request_uri;
        } # managed by Certbot

        listen 80;
        listen [::]:80;

        server_name preview.musical-artifacts.com;
        return 404; # managed by Certbot
}
```


/etc/nginx/sites-available/preview-api.musical-artifacts.com:
```
server {
        server_name preview-api.musical-artifacts.com;

        location /static/processed_files {
                #autoindex on;
                alias /home/ubuntu/musical-artifacts-preview/server/processed_files;
        }

        location /guitarix.json {
                alias /home/ubuntu/musical-artifacts-preview/server/guitarix.json;
                add_header Access-Control-Allow-Origin *;
        }

        location /api/ {
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_pass http://localhost:3000/;
        }

        listen [::]:443 ssl; # managed by Certbot
        listen 443 ssl; # managed by Certbot
        ssl_certificate /etc/letsencrypt/live/preview-api.musical-artifacts.com/fullchain.pem; # managed by Certbot
        ssl_certificate_key /etc/letsencrypt/live/preview-api.musical-artifacts.com/privkey.pem; # managed by Certbot
        include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
        ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
        if ($host = preview-api.musical-artifacts.com) {
                return 301 https://$host$request_uri;
        } # managed by Certbot

        server_name preview-api.musical-artifacts.com;

        listen 80;
        listen [::]:80;

        return 404; # managed by Certbot
}
```
