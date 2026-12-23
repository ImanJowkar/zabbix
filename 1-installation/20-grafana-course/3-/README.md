## Zabbix Datasource
[postgres download and install](https://www.postgresql.org/download/linux/)
[zabbix download and install](https://www.zabbix.com/zabbix_cloud)
```sh

# install posgresql
sudo apt install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh

sudo apt update
sudo apt install postgresql-18


## install zabbix
wget https://repo.zabbix.com/zabbix/8.0/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_8.0+ubuntu26.04_all.deb
dpkg -i zabbix-release_latest_8.0+ubuntu26.04_all.deb
apt update

apt install zabbix-server-pgsql zabbix-frontend-php php8.5-pgsql zabbix-nginx-conf zabbix-sql-scripts zabbix-agent2

apt install zabbix-agent2-plugin-mongodb zabbix-agent2-plugin-mssql zabbix-agent2-plugin-postgresql

sudo -u postgres createuser --pwprompt zabbix
sudo -u postgres createdb -O zabbix zabbix


zcat /usr/share/zabbix/sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix

vim  /etc/zabbix/zabbix_server.conf
-------
DBPassword=password
--------

systemctl restart zabbix-server zabbix-agent2 nginx php8.5-fpm
systemctl enable zabbix-server zabbix-agent2 nginx php8.5-fpm


# go to zabbix and create read only user

```
![alt text](img/1.png)
![alt text](img/2.png)


[go to this page for downloading zabbix datasource](https://grafana.com/grafana/plugins/alexanderzobnin-zabbix-app/)


```sh
podman cp alexanderzobnin-zabbix-app-6.13.0.linux-amd64.zip grafana:/var/lib/grafana/plugins

podman exec -ti grafana sh
cd /var/lib/grafana/plugins/
unzip alexanderzobnin-zabbix-app-6.13.0.linux-amd64.zip
exit


podman restart grafana




```



















