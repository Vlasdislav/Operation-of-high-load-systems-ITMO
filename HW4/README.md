# WEB. High Performance WEB и CDN

## Задание 1. Создание Server Pool для backend (10 баллов)

### Создайте у себя в home dir 2 папки ~/backend1 и ~/backend2, в каждой из которых должен лежать 1 index.html

```bash
$ mkdir backend1 backend2
$ echo "<h1>Response from Backend Server 1</h1>" > backend1/index.html && \
    echo "<h2>*** Response from Backend Server 2 ***</h2>" > backend2/index.html
```

### Внутри этих папок запустите питоновый http сервер на портах 8081 и 8082 соответсвенно

```bash
~/backend1$ python3 -m http.server 8081 &
[1] 7090
~/backend1$ Serving HTTP on 0.0.0.0 port 8081 (http://0.0.0.0:8081/) ...
127.0.0.1 - - [29/Oct/2025 23:07:36] "GET / HTTP/1.1" 200 -

```

```bash
~/backend2$ python3 -m http.server 8082 &
[1] 7216
~/backend2$ Serving HTTP on 0.0.0.0 port 8082 (http://0.0.0.0:8082/) ...
127.0.0.1 - - [29/Oct/2025 23:09:30] "GET / HTTP/1.1" 200 -

```

## Задание 2. DNS Load Balancing с помощью dnsmasq (20 баллов)

## При помощи dnsmasq создайте 2 A записи 

```bash
$ sudo mkdir -p /etc/dnsmasq.d
$ sudo nano /etc/dnsmasq.d/custom.conf
$ cat /etc/dnsmasq.d/custom.conf
``` 

```bash
address=/my-awesome-highload-app.local/127.0.0.1
address=/my-awesome-highload-app.local/127.0.0.2
```

## Запустите dnsmasq и при помощи dig обратитесь к 127.0.0.1 для резолва my-awesome-highload-app.local

```bash
$ sudo systemctl restart dnsmasq
$ dig @127.0.0.1 my-awesome-highload-app.local
```

```bash

; <<>> DiG 9.18.16-1~deb12u1-Debian <<>> @127.0.0.1 my-awesome-highload-app.local
; (1 server found)
;; global options: +cmd
;; Got answer:
;; WARNING: .local is reserved for Multicast DNS
;; You are currently testing what happens when an mDNS query is leaked to DNS
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 5054
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;my-awesome-highload-app.local. IN      A

;; ANSWER SECTION:
my-awesome-highload-app.local. 0 IN     A       127.0.0.2
my-awesome-highload-app.local. 0 IN     A       127.0.0.1

;; Query time: 0 msec
;; SERVER: 127.0.0.1#53(127.0.0.1) (UDP)
;; WHEN: Wed Oct 29 23:38:13 UTC 2025
;; MSG SIZE  rcvd: 90

```

В секции `ANSWER` есть две записи A (127.0.0.2, 127.0.0.1)

## Проанализируйте вывод, что произойдет с DNS записями если backend2 сервер сломается?

Найдем PID процесса, чтобы его убить

```bash
$ ps aux | grep "python3 -m http.server 8082"
```

Получаем PID = 7216
```bash
stas        7216  0.0  0.5 102900 20152 pts/3    S    23:06   0:00 python3 -m http.server 8082
stas       10600  0.0  0.0   7468  2192 pts/1    S+   23:48   0:00 grep python3 -m http.server 8082
```

Убиваем
```bash
$ kill 7216
```

Проверяем
```bash
$ curl localhost:8081
```
```html
<h1>Response from Backend Server 1</h1>
```

```bash
$ curl localhost:8082
```
```bash
curl: (7) Failed to connect to localhost port 8082 after 4 ms: Couldn't connect to server
```

Теперь проверим А-записи

```bash
$ dig @127.0.0.1 my-awesome-highload-app.local
```
```bash

; <<>> DiG 9.18.16-1~deb12u1-Debian <<>> @127.0.0.1 my-awesome-highload-app.local
; (1 server found)
;; global options: +cmd
;; Got answer:
;; WARNING: .local is reserved for Multicast DNS
;; You are currently testing what happens when an mDNS query is leaked to DNS
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 34785
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;my-awesome-highload-app.local. IN      A

;; ANSWER SECTION:
my-awesome-highload-app.local. 0 IN     A       127.0.0.2
my-awesome-highload-app.local. 0 IN     A       127.0.0.1

;; Query time: 0 msec
;; SERVER: 127.0.0.1#53(127.0.0.1) (UDP)
;; WHEN: Wed Oct 29 23:53:47 UTC 2025
;; MSG SIZE  rcvd: 90

```

Получается, что мы по прежнему видим 2 A. Получаем, что `dnsmasq` не проверяет на доступность сервера, а значит, что клиенту может прийти адрес ведущий на несуществующий сервер.

## Задание 3. Балансировка Layer 4 с  с помощью IPVS (35 баллов)

### Создайте dummy1 интерфейс с адресом 192.168.100.1/32

```bash
$ sudo ip link add dummy1 type dummy
$ sudo ip addr add 192.167.100.1/32 dev dummy1
$ sudo ip link set dummy1 up
$ sudo ip addr show dummy1
```

```bash
4: dummy1: <BROADCAST,NOARP,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 32:c1:64:ad:d5:06 brd ff:ff:ff:ff:ff:ff
    inet 192.167.100.1/32 scope global dummy1
       valid_lft forever preferred_lft forever
    inet6 fe80::30c1:64ff:fead:d506/64 scope link 
       valid_lft forever preferred_lft forever
```

### Используя ipvsadm создайте VS для TCP порта 80 ведущего в 127.0.0.1:8081 и 127.0.0.1:8082 использующего round-robin тип балансировки

Делаем проверки на существование модуля и загружаем его
```bash
$ lsmod | grep ip_vs
$ sudo modprobe ip_vs
$ lsmod | grep ip_vs
```

```bash
ip_vs                 188416  0
nf_conntrack          188416  5 xt_conntrack,nf_nat,nf_conntrack_netlink,xt_MASQUERADE,ip_vs
nf_defrag_ipv6         24576  2 nf_conntrack,ip_vs
libcrc32c              16384  4 nf_conntrack,nf_nat,nf_tables,ip_vs
```

Создадим виртуальный сервер
```bash
$ sudo ipvsadm -A -t 192.168.100.1:80 -s rr
```

Добавим бэкенд сервера
```bash
$ sudo ipvsadm -a -t 192.168.100.1:80 -r 127.0.0.1:8081 -m
$ sudo ipvsadm -a -t 192.168.100.1:80 -r 127.0.0.1:8082 -m
```

Проверим конфигурацию IPVS
```bash
$ sudo ipvsadm -L -n
```
```bash
IP Virtual Server version 1.2.1 (size=4096)
Prot LocalAddress:Port Scheduler Flags
  -> RemoteAddress:Port           Forward Weight ActiveConn InActConn
TCP  192.168.100.1:80 rr
  -> 127.0.0.1:8081               Masq    1      0          0         
  -> 127.0.0.2:8082               Masq    1      0          0 
```
Видим виртуальный сервер, использующего round-robin тип балансировки. Равномерное распределение серверов.

### Используя curl сходите в http://192.168.100.1 продемонстрируйте счетчики на ipvs, убедитесь, что балансировка происходит.

Делаем несколько (4) обращений
```bash
$ curl http://192.168.100.1
```

Получаем после каждого одну последовательную строчк
```html
<h2>*** Response from Backend Server 2 ***</h2>
<h1>Response from Backend Server 1</h1>
<h2>*** Response from Backend Server 2 ***</h2>
<h1>Response from Backend Server 1</h1>
```

Еще раз проверим конфигурацию IPVS
```bash
$ sudo ipvsadm -L -n
```
```bash
IP Virtual Server version 1.2.1 (size=4096)
Prot LocalAddress:Port Scheduler Flags
  -> RemoteAddress:Port           Forward Weight ActiveConn InActConn
TCP  192.168.100.1:80 rr
  -> 127.0.0.1:8081               Masq    1      0          2         
  -> 127.0.0.1:8082               Masq    1      0          2
```
Судя по выводам тип round-robin действительно применен. Счетчики `InActConn` изменили свое значение в соответствии с количеством переходов на свой сервер.

## Задание 4. Балансировка L7 с помощью NGINX (35 баллов)

### Создайте пул из  127.0.0.1:8081 и 127.0.0.1:8082 в nginx с active-backup балансировкой.

Запишем кофигурацию nginx
```bash
$ sudo nano /etc/nginx/conf.d/highload.conf
$ cat /etc/nginx/conf.d/highload.conf
```
```json
upstream backend_pool {
    server 127.0.0.1:8081 max_fails=7 fail_timeout=30s;
    server 127.0.0.1:8082 backup;
}

server {
    listen 127.0.0.1:8888;
    
    location / {
        proxy_pass http://backend_pool;
        proxy_set_header X-high-load-test 123;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Проверим синтаксис
```bash
$ sudo nginx -t
```

```bash
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Перезапустим nginx
```bash
$ sudo systemctl restart nginx
$ sudo systemctl status nginx
```
```bash
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Thu 2025-10-30 01:09:22 UTC; 45s ago
       Docs: man:nginx(8)
    Process: 15752 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_process on; (code=exited, status=0/SUCCESS)
    Process: 15754 ExecStart=/usr/sbin/nginx -g daemon on; master_process on; (code=exited, status=0/SUCCESS)
   Main PID: 15755 (nginx)
      Tasks: 2 (limit: 4504)
     Memory: 1.7M
        CPU: 39ms
     CGroup: /system.slice/nginx.service
lines 1-11
```

```bash
$ curl -v http://127.0.0.1:8888
```
```html
*   Trying 127.0.0.1:8888...
* Connected to 127.0.0.1 (127.0.0.1) port 8888 (#0)
> GET / HTTP/1.1
> Host: 127.0.0.1:8888
> User-Agent: curl/7.88.1
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.22.1
< Date: Thu, 30 Oct 2025 01:11:19 GMT
< Content-Type: text/html
< Content-Length: 40
< Connection: keep-alive
< Last-Modified: Wed, 29 Oct 2025 23:02:42 GMT
< 
<h1>Response from Backend Server 1</h1>
* Connection #0 to host 127.0.0.1 left intact
```


### Убедитесь, что переключение на backup сервер происходит после 7 неудачных попыток сходить в активный сервер.

Убиваем активный сервер
```bash
$ ps aux | grep "python3 -m http.server 8081"
```
Нашли нужный PID = 7090
```bash
stas        7090  0.0  0.4 102900 18820 pts/2    S    окт29   0:02 python3 -m http.server 8081
stas       16215  0.0  0.0   7468  2192 pts/7    S+   01:17   0:00 grep python3 -m http.server 8081
```

```bash
$ kill 7090
```

Теперь пытаемся 8 раз обратиться к серверу
```bash
$ for i in {1..8}; do curl http://127.0.0.1:8888; sleep 1; done
```
```bash
<html>
<head><title>502 Bad Gateway</title></head>
<body>
<center><h1>502 Bad Gateway</h1></center>
<hr><center>nginx/1.22.1</center>
</body>
</html>
<html>
<head><title>502 Bad Gateway</title></head>
<body>
<center><h1>502 Bad Gateway</h1></center>
<hr><center>nginx/1.22.1</center>
</body>
</html>
<html>
<head><title>502 Bad Gateway</title></head>
<body>
<center><h1>502 Bad Gateway</h1></center>
<hr><center>nginx/1.22.1</center>
</body>
</html>
<html>
<head><title>502 Bad Gateway</title></head>
<body>
<center><h1>502 Bad Gateway</h1></center>
<hr><center>nginx/1.22.1</center>
</body>
</html>
<html>
<head><title>502 Bad Gateway</title></head>
<body>
<center><h1>502 Bad Gateway</h1></center>
<hr><center>nginx/1.22.1</center>
</body>
</html>
<html>
<head><title>502 Bad Gateway</title></head>
<body>
<center><h1>502 Bad Gateway</h1></center>
<hr><center>nginx/1.22.1</center>
</body>
</html>
<html>
<head><title>502 Bad Gateway</title></head>
<body>
<center><h1>502 Bad Gateway</h1></center>
<hr><center>nginx/1.22.1</center>
</body>
</html>
<h2>*** Response from Backend Server 2 ***</h2>
```

Первые 7 действительно выдают ошибки и последний 8-ой переключился на бекап сервер

### Nginx должен слушать только 127.0.0.1 tcp порт 8888 и проставлять заголовок X-high-load-test 123 проксируя в аптсрим. Покажите при помощи tshark http запрос и ответ

Создадим тестовый endpoint который покажет все заголовки

```bash
$ echo "<?php print_r(\$_SERVER); ?>" > /tmp/headers.php
cd /tmp && python3 -m http.server 8083 --bind 127.0.0.1 &
```

В терминале 1 - запускаем tshark на всех портах
```bash
$ sudo tshark -i lo -f "tcp port 8888 or tcp port 8081 or tcp port 8082" -Y "http" -V
```
В терминале 2 - делаем запрос
```bash
$ curl -v http://127.0.0.1:8888/
```

```html
*   Trying 127.0.0.1:8888...
* Connected to 127.0.0.1 (127.0.0.1) port 8888 (#0)
> GET / HTTP/1.1
> Host: 127.0.0.1:8888
> User-Agent: curl/7.88.1
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.22.1
< Date: Thu, 30 Oct 2025 01:38:10 GMT
< Content-Type: text/html
< Content-Length: 40
< Connection: keep-alive
< Last-Modified: Wed, 29 Oct 2025 23:02:42 GMT
< 
<h1>Response from Backend Server 1</h1>
* Connection #0 to host 127.0.0.1 left intact
```
Теперь бэкенды работают и NGINX отвечает с кодом 200
