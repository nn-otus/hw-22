## ДЗ-22 Настройка мониторинга
#### Задача:
* Настроить дашборд с 4-мя графиками
+ память;
+ процессор;
+ диск;
+ сеть.  
Настроить на одной из систем:  
+ zabbix (использовать screen (комплексный экран);
+ prometheus - grafana.

### 1. Prometheus + Grafana
<details>
<summary>
##### Установка Prometheus + Grafana 

</summary>  

```
 useradd --no-create-home --shell /bin/false prometheus
 useradd --no-create-home --shell /bin/false grafana
wget https://github.com/prometheus/prometheus/releases/download/v3.7.3/prometheus-3.7.3.linux-amd64.tar.gz
tar xvf prometheus-3.7.3.linux-amd64.tar.gz

mkdir -p /etc/prometheus /var/lib/prometheus
cp prometheus promtool /usr/local/bin/
cp -r consoles/ console_libraries/ /etc/prometheus/
cp prometheus.yml /etc/prometheus/
chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus

root@u22-titan:~# cat /etc/systemd/system/prometheus.service
[Unit]
Description=Prometheus Monitoring
After=network-online.target

[Service]
User=prometheus
ExecStart=/usr/local/bin/prometheus   --config.file=/etc/prometheus/prometheus.yml   --storage.tsdb.path=/var/lib/prometheus   --web.listen-address=0.0.0.0:9090

[Install]
WantedBy=multi-user.target
root@u22-titan:~#

systemctl enable --now prometheus
root@u22-titan:~# systemctl status prometheus
● prometheus.service - Prometheus Monitoring
     Loaded: loaded (/etc/systemd/system/prometheus.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2025-12-03 07:22:35 UTC; 6 days ago
   Main PID: 202691 (prometheus)
      Tasks: 10 (limit: 2237)
     Memory: 633.3M
        CPU: 2h 28min 24.111s
     CGroup: /system.slice/prometheus.service
             └─202691 /usr/local/bin/prometheus --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/var/lib/prometheus --web.listen-add>

tcp   LISTEN 0      4096               *:9090            *:*    users:(("prometheus",pid=202691,fd=6)) uid:1001 ino:1298711 sk:1021 cgroup:/system.slice/prometheus.service v6only:0 <->
root@u22-titan:/etc/prometheus#
```
GRAFANA
```
apt install -y apt-transport-https software-properties-common
mkdir -p /etc/apt/keyrings/
curl -fsSL https://packages.grafana.com/gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/grafana.gpg
cat /etc/apt/keyrings/grafana.gpg
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
gpg --dearmor -o /etc/apt/keyrings/grafana.gpg /root/gpg.key

wget https://dl.grafana.com/oss/release/grafana_11.2.0_amd64.deb
apt install -y ./grafana_11.2.0_amd64.deb
systemctl enable --now grafana-server
systemctl status grafana-server
root@u22-titan:/etc/prometheus# systemctl status grafana-server
● grafana-server.service - Grafana instance
     Loaded: loaded (/lib/systemd/system/grafana-server.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2025-12-03 07:25:29 UTC; 6 days ago
       Docs: http://docs.grafana.org
   Main PID: 202708 (grafana)
      Tasks: 20 (limit: 2237)
     Memory: 132.9M
        CPU: 1h 36min 52.026s
     CGroup: /system.slice/grafana-server.service
             └─202708 /usr/share/grafana/bin/grafana server --config=/etc/grafana/grafana.ini --pidfile=/run/grafana/grafana-server.pid --packaging=d>

```  
</details>

### 2. Экспортеры  

Передачу данных в Prometheus настраиваем через экспортеры. 
Для Linux ставим дефолтный экспортер node_exporter-1.8.2.linux-amd64
<details>
Установка:  

```
tar xvf node_exporter-1.8.2.linux-amd64.tar.gz
cp node_exporter-1.8.2.linux-amd64/node_exporter /usr/local/bin/
useradd --no-create-home --shell /bin/false node_exporter
chown node_exporter:node_exporter /usr/local/bin/node_exporter
nano /etc/systemd/system/node_exporter.service
cat /etc/systemd/system/node_exporter.service
[Unit]
Description=Prometheus Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter
Restart=on-failure

[Install]
WantedBy=multi-user.target
root@pve2:~#

systemctl enable --now node_exporter

systemctl status node_exporter
● node_exporter.service - Prometheus Node Exporter
     Loaded: loaded (/etc/systemd/system/node_exporter.service; enabled; vendor preset: enabled)
     Active: active (running) since Tue 2025-11-18 16:24:38 MSK; 2 weeks 6 days ago
   Main PID: 1390 (node_exporter)
      Tasks: 37 (limit: 77134)
     Memory: 27.8M
        CPU: 4h 24min 35.566s
     CGroup: /system.slice/node_exporter.service
             └─1390 /usr/local/bin/node_exporter
```  

Если SELINUX:
```
  chcon -t bin_t /usr/local/bin/node_exporter
  setenforce 1
```  
</details>

Для Windows используем совместимую с 2012R2 версию windows_exporter v0.28.2.
```
windows_exporter.exe --config.file="C:\Program Files\windows_exporter\windows_exporter.yaml"
```
### 3. Проверка
Подключаемся веб-браузером по ip Prometheus на порт 9090
![Скриншот prometheus page](pics/1_prometheus_page.PNG)  

Дашборд Prometheus в Grafana
![Скриншот prometheus-grafana page](pics/2_prometheus_grafana.PNG)

Пример экспортируемых с серверов метрик
![Скриншот exporter page](pics/3_prometheus_metrics.PNG)  

Популярнейший дашборд для node_exporter  
![Скриншот grafana](pics/4_grafana.PNG)

### 4. Zabbix
По условиям задачи требуется настроить zabbix:  
```  
nn@zbx-01:~$ zabbix_server -V
zabbix_server (Zabbix) 6.4.21
Revision 58bcc6747a9 27 January 2025, compilation time: Jan 27 2025 09:57:51
...
```  

Дефолтный дашборд zabbix:  
![zabbix start dashboard](pics/5_zabbix_view.PNG) 

Комплексный экран. Должно быть указано имя исполнителя ДЗ:  
![zabbix 4 counters](pics/6_zabbix.PNG)

## Домашнее задание 22 выполнено






