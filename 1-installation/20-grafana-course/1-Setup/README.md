# install grafana on ubuntu (Open Source Software)
```sh

sudo apt-get install -y apt-transport-https wget gnupg

sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/grafana.asc https://apt.grafana.com/gpg-full.key
sudo chmod 644 /etc/apt/keyrings/grafana.asc

echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list

# Updates the list of available packages
sudo apt-get update

# Installs the latest OSS release:
sudo apt-get install grafana

```


# download deb and rpm package directly
```sh
sudo apt-get install -y adduser libfontconfig1 musl
wget https://dl.grafana.com/grafana/release/13.3.0/grafana_13.3.0_40412481033_linux_amd64.deb
sudo dpkg -i grafana_13.3.0_40412481033_linux_amd64.deb


sudo yum install -y https://dl.grafana.com/grafana/release/13.3.0/grafana_13.3.0_40412481033_linux_amd64.rpm


cp yesoreyeram-infinity-datasource-4.0.0.linux-amd64.zip /var/lib/grafana/
cp alexanderzobnin-zabbix-app-6.6.0.linux-amd64.zip /var/lib/grafana/plugins-bundled/

unzip yesoreyeram-infinity-datasource-4.0.0.linux-amd64.zip
systemctl restart grafana-server.service


unzip alexanderzobnin-zabbix-app-6.6.0.linux-amd64.zip
systemctl restart grafana-server.service

```

# Grafana with sqlite without nginx
```sh
apt update
apt install -y podman podman-compose

mkdir grafana
cd grafana


docker compose -f docker-compose.no-nginx.yaml up -d

# reset admin password
docker compose exec grafana grafana cli admin reset-admin-password 'NewStrongPassword'

docker compose exec grafana grafana-cli admin reset-admin-password 'NewStrongPassword'


# add plugin manually

cp /home/iman/alexanderzobnin-zabbix-app-6.6.0.linux-amd64.zip /var/lib/docker/volumes/grafana_data/_data/plugins/
docker compose -f docker-compose-pgsql.yaml exec -ti grafana bash
cd /var/lib/grafana/plugins
unzip alexanderzobnin-zabbix-app-6.6.0.linux-amd64.zip

exit

docker compose -f docker-compose-pgsql.yaml restart grafana


```


# Grafana with sqlite and nginx

```sh
apt update
apt install -y podman podman-compose

mkdir grafana
cd grafana
mkdir -p certs nginx/conf.d

openssl req -x509 -newkey rsa:4096 -sha256 -nodes \
  -keyout certs/privkey.pem \
  -out certs/fullchain.pem \
  -days 3650 \
  -subj "/CN=192.168.85.74" \
  -addext "subjectAltName=IP:192.168.85.74"

tree certs/

vim nginx/nginx.conf
----------
user nginx;
worker_processes auto;

events {
    worker_connections 2048;
    multi_accept on;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    limit_req_zone $binary_remote_addr zone=login_limit:10m rate=5r/m;
    server_tokens off;

    access_log /dev/stdout;
    error_log /dev/stderr warn;

    sendfile on;
    tcp_nopush on;
    keepalive_timeout 65;

    client_max_body_size 10m;

    client_body_timeout 10s;
    client_header_timeout 10s;
    send_timeout 30s;

    map $http_upgrade $connection_upgrade {
        default upgrade;
        '' close;
    }

    include /etc/nginx/conf.d/*.conf;
}
----------



vim nginx/conf.d/grafana.conf
-------
upstream grafana {
    server grafana:3000;
    keepalive 32;
}

server {
    listen 80;
    server_name 192.168.85.74;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name  192.168.85.74;

    ssl_certificate     /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;

    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;

    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    location / {
        proxy_pass http://grafana;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header Connection "";

        proxy_connect_timeout 5s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }

    location /api/live/ {
        proxy_pass http://grafana;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;

        proxy_read_timeout 3600s;
    }


    location = /login {
        limit_req zone=login_limit burst=10 nodelay;

        proxy_pass http://grafana;

        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
}
}
-------



docker compose -f docker-compose-sqlite.yaml up -d



# reset admin password
docker compose exec grafana grafana cli admin reset-admin-password 'NewStrongPassword'

docker compose exec grafana grafana-cli admin reset-admin-password 'NewStrongPassword'





```

## Get wild-card certificate
```sh
sudo certbot certonly --manual --preferred-challenges dns -d "*.mydomain.com" -d mydomain.com



```


# Grafana with pgsql

```sh

docker compose -f docker-compose-pgsql.yaml up -d


docker compose -f docker-compose-pgsql.yaml exec postgres psql -U grafana -d grafana
select * from data_source;

```

