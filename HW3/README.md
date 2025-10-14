# Сетевой стек

## Анализ состояний TCP-соединений (25 баллов)

### Запустите Python HTTP сервер на порту 8080:
```bash
$ python3 -m http.server 8080
```
```bash
Serving HTTP on 0.0.0.0 port 8080 (http://0.0.0.0:8080/) ...
```

### Проверяйте слушающие TCP-сокеты с помощью утилиты `ss`` найдите сокет с вашим http сервером
```bash
$ ss -tlnp | grep 8080
```
```bash
LISTEN 0      5            0.0.0.0:8080       0.0.0.0:*    users:(("python3",pid=5665,fd=3))
```
- `-t` - показывает только TCP-соединения
- `-l` - отображает только прослушивающиес сокеты
- `-n` - выводит номера портов и IP-адреса в числовом виде (не доменные имена)
- `-p` - показывает процесс (PID и имя программы), которому принадлежит сокет 

### Подключитесь к серверу через curl
```bash
$ curl http://localhost:8080
```
Ответ сервера
```bash
127.0.0.1 - - [14/Oct/2025 19:44:46] "GET / HTTP/1.1" 200 -
```
Вывод команды
```html
<!DOCTYPE HTML>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Directory listing for /</title>
</head>
<body>
<h1>Directory listing for /</h1>
<hr>
<ul>
<li><a href=".bash_history">.bash_history</a></li>
<li><a href=".bash_logout">.bash_logout</a></li>
<li><a href=".bashrc">.bashrc</a></li>
<li><a href=".boto">.boto</a></li>
<li><a href=".cache/">.cache/</a></li>
<li><a href=".config/">.config/</a></li>
<li><a href=".dist/">.dist/</a></li>
<li><a href=".docker/">.docker/</a></li>
<li><a href=".dotnet/">.dotnet/</a></li>
<li><a href=".face">.face</a></li>
<li><a href=".face.icon">.face.icon@</a></li>
<li><a href=".gitconfig">.gitconfig</a></li>
<li><a href=".gnupg/">.gnupg/</a></li>
<li><a href=".ICEauthority">.ICEauthority</a></li>
<li><a href=".icons/">.icons/</a></li>
<li><a href=".java/">.java/</a></li>
<li><a href=".lesshst">.lesshst</a></li>
<li><a href=".local/">.local/</a></li>
<li><a href=".mozilla/">.mozilla/</a></li>
<li><a href=".pki/">.pki/</a></li>
<li><a href=".profile">.profile</a></li>
<li><a href=".ssh/">.ssh/</a></li>
<li><a href=".themes/">.themes/</a></li>
<li><a href=".vscode/">.vscode/</a></li>
<li><a href=".wget-hsts">.wget-hsts</a></li>
<li><a href="a.out">a.out</a></li>
<li><a href="Desktop/">Desktop/</a></li>
<li><a href="homework_key">homework_key</a></li>
<li><a href="shm_creator">shm_creator</a></li>
<li><a href="shm_creator.c">shm_creator.c</a></li>
<li><a href="VisualStudio/">VisualStudio/</a></li>
<li><a href="%D0%92%D0%B8%D0%B4%D0%B5%D0%BE/">Видео/</a></li>
<li><a href="%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B/">Документы/</a></li>
<li><a href="%D0%97%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B8/">Загрузки/</a></li>
<li><a href="%D0%98%D0%B7%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F/">Изображения/</a></li>
<li><a href="%D0%9C%D1%83%D0%B7%D1%8B%D0%BA%D0%B0/">Музыка/</a></li>
<li><a href="%D0%9E%D0%B1%D1%89%D0%B5%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF%D0%BD%D1%8B%D0%B5/">Общедоступные/</a></li>
<li><a href="%D0%A0%D0%B0%D0%B1%D0%BE%D1%87%D0%B8%D0%B9%20%D1%81%D1%82%D0%BE%D0%BB/">Рабочий стол/</a></li>
<li><a href="%D0%A8%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D1%8B/">Шаблоны/</a></li>
</ul>
<hr>
</body>
</html>
```

### Проанализируйте состояние TCP-сокетов для порта 8080, объясните, почему есть сокет в состоянии TIME-WAIT, его роль и почему его нельзя удалить
Пытаюсь посмотреть соединения в том числе и в состоянии TIME-WAIT
```bash
$ ss -tan | grep 8080
```
Отсутствуют состояни TIME-WAIT
```bash
LISTEN 0      5            0.0.0.0:8080        0.0.0.0:* 
```
Пытасюь получить такие соединения. Для этого на сервере запускаю
```bash
$ nc -l 8080
```
На клиенте
```bash
nc localhost 8080
```
Прерываю работу клиента: `Ctrl + C`. Проверяю
```bash
$ ss -tan | grep TIME-WAIT
```
```bash
TIME-WAIT 0      0          127.0.0.1:34500      127.0.0.1:8080 
```
**TIME-WAIT** - одно из состояний TCP-соединения, позволяющее системе убедиться в том, что в данном соеденинении действительно прекращена передача данных и никакие данные не были потеряны.
- Гарантируется, что последний ACK получит конечный пункт передачи. Пакет может потерять и удаленная сторона отправит FIN еще раз
- Защищает от перепутывания данных старого соединения с новым на том же IP и порту, если клиентсике приложения быстро создают новые TCP-соединения
- Длительность по умолчанию в Linux 60 секунд (2 * MSL)

**Почему его нельзя удалить.** Сокет в этом состоянии уже "закрыт" для приложений, но должен оставаться в системе, чтобы гарантировать корректное завершение процесса разрыва соединения, а именно гарантия того, что пакеты старого соединения не попали в новое соединение тем самым избегаем потерю или дублирование данных.
### Опишите, к каким проблемам может привести большое количество TIME-WAIT сокетов
1. Исчерпание свободных локальных портов для подключения, в этом случае новые исходящие соединения создать не получится - будет выдаваться ошибка
2. Увеличение использования оперативной памяти. Для каждого TIME-WAIT сокета в ядре резервируется память, если таких сокетов много, то это может привести к снижению проихводительности
3. Обработка большого числа записей в таблицах соединений тормозит работу TCP/IP-стека


## Динамическая маршрутизация с BIRD (35 баллов)

### Создайте dummy-интерфейс с адресом `192.168.14.88/32`, назовите его `service_0`
```bash
$ sudo ip link add service_0 type dummy
$ sudo ip addr add 192.168.14.88/32 dev service_0
$ sudo ip link set service_0 up
$ sudo ip addr show service_0
```
```bash
4: service_0: <BROADCAST,NOARP,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 9a:c4:81:10:d3:75 brd ff:ff:ff:ff:ff:ff
    inet 192.168.14.88/32 scope global service_0
       valid_lft forever preferred_lft forever
    inet6 fe80::98c4:81ff:fe10:d375/64 scope link 
       valid_lft forever preferred_lft forever
```

### При помощи BIRD проаннонсируйте этот адрес при помощи протокола RIP v2 включенного на вашем интерфейсе (`eth0`/`ens33`), а так же любой другой будущий адрес из подсети `192.168.14.0/24` но только если у него будет маска подсети `/32` и имя будет начинаться на `service_`

### Создайте ещё три интерфейса:

**service_1 192.168.14.1/30**
```bash
$ sudo ip link add service_1 type dummy
$ sudo ip addr add 192.168.14.1/30 dev service_1
$ sudo ip link set service_1 up
```
**service_2 192.168.10.4/32**
```bash
$ sudo ip link add service_2 type dummy
$ sudo ip addr add 192.168.10.4/32 dev service_2
$ sudo ip link set service_2 up
```
**srv_1 192.168.14.4/32**
```bash
$ sudo ip link add srv_1 type dummy
$ sudo ip addr add 192.168.14.4/32 dev srv_1
$ sudo ip link set srv_1 up
```
```bash
$ sudo nano /etc/bird/bird.conf
```
```bird
protocol rip rip_service {
    debug all;

    interface "eth0" {
        mode broadcast;
        version 2;
        split_horizon yes;
    };

    export filter filter_service_prefixes;
};

filter filter_service_prefixes {
    if net ~ [ 192.168.14.0/24{32,32} ] && (iface ~ "service_*") then accept;
    reject;
}
```
Перезапустим службу и проверим статус
```bash
$ sudo systemctl restart bird
$ sudo systemctl status bird
```
```bash
● bird.service - BIRD Internet Routing Daemon
     Loaded: loaded (/lib/systemd/system/bird.service; enabled; preset: enabled)
     Active: active (running) since Tue 2025-10-14 22:27:28 UTC; 4s ago
    Process: 15289 ExecStartPre=/usr/lib/bird/prepare-environment (code=exited, status=0/SUCCESS)
    Process: 15296 ExecStartPre=/usr/sbin/bird -p (code=exited, status=0/SUCCESS)
   Main PID: 15297 (bird)
      Tasks: 1 (limit: 4504)
     Memory: 884.0K
        CPU: 28ms
     CGroup: /system.slice/bird.service
             └─15297 /usr/sbin/bird -f -u bird -g bird
```

### С помощью `tcpdump` докажите, что анонсируются только нужные адреса, без лишних.
```bash
$ sudo tcpdump -ni enp0s3 -n udp port 520 -vvv -A
```
```bash
tcpdump: listening on enp0s3, link-type EN10MB (Ethernet), snapshot length 262144 bytes
22:33:39.554786 IP (tos 0xc0, ttl 1, id 57085, offset 0, flags [none], proto UDP (17), length 52)
    10.0.2.15.520 > 224.0.0.9.520: [bad udp cksum 0xec49 -> 0x3e80!] 
        RIPv2, Response, length: 24, routes: 1 or less
          AFI IPv4,   192.168.14.88/32, tag 0x0000, metric: 1, next-hop: self
        0x0000:  0202 0000 0002 0000 c0a8 0e58 ffff ffff
        0x0010:  0000 0000 0000 0001
E..4........
......  ..... .I...........X............
22:34:09.557525 IP (tos 0xc0, ttl 1, id 58684, offset 0, flags [none], proto UDP (17), length 52)
    10.0.2.15.520 > 224.0.0.9.520: [bad udp cksum 0xec49 -> 0x3e80!] 
        RIPv2, Response, length: 24, routes: 1 or less
          AFI IPv4,   192.168.14.88/32, tag 0x0000, metric: 1, next-hop: self
        0x0000:  0202 0000 0002 0000 c0a8 0e58 ffff ffff
        0x0010:  0000 0000 0000 0001
E..4.<......
......  ..... .I...........X...........
```
- `-n` - не преобразовывать адреса в имена (показывать IP вместо DNS-имен)
- `-i` enp0s3 - слушать на интерфейсе enp0s3
- `udp port 520` - фильтровать только UDP трафик на порту 520 (стандартный порт RIP)
- `-vvv` - максимально подробный вывод (triple verbose)
- `-A` - показывать содержимое пакетов в ASCII формате

Раз в 30 секунд анонсируется только `service_0` только он удовлетворяет всем наложенным ограничениям (по названию и маски подсети)

## Настройка фаервола/ Host Firewalling (25 баллов)

### С помощью `iptables` или `nftables` создайте правило, запрещающее подключения к порту 8080
Создаем таблицу и цепочку
```bash
$ sudo nft add table inet filter
$ sudo nft add chain inet filter input '{ type filter hook input priority 0; policy accept; }'
```
Блокируем входящие подключения на порт
```bash
$ sudo nft add rule inet filter input tcp dport 8080 drop
```
Посмотреть правила
```bash
$ sudo nft list ruleset
```
```bash
# Warning: table ip nat is managed by iptables-nft, do not touch!
table ip nat {
        chain DOCKER {
                iifname "docker0" counter packets 0 bytes 0 return
        }

        chain POSTROUTING {
                type nat hook postrouting priority srcnat; policy accept;
                oifname != "docker0" ip saddr 172.17.0.0/16 counter packets 0 bytes 0 masquerade
        }

        chain PREROUTING {
                type nat hook prerouting priority dstnat; policy accept;
                fib daddr type local counter packets 0 bytes 0 jump DOCKER
        }

        chain OUTPUT {
                type nat hook output priority -100; policy accept;
                ip daddr != 127.0.0.0/8 fib daddr type local counter packets 0 bytes 0 jump DOCKER
        }
}
# Warning: table ip filter is managed by iptables-nft, do not touch!
table ip filter {
        chain DOCKER {
        }

        chain DOCKER-ISOLATION-STAGE-1 {
                iifname "docker0" oifname != "docker0" counter packets 0 bytes 0 jump DOCKER-ISOLATION-STAGE-2
                counter packets 0 bytes 0 return
        }

        chain DOCKER-ISOLATION-STAGE-2 {
                oifname "docker0" counter packets 0 bytes 0 drop
                counter packets 0 bytes 0 return
        }

        chain FORWARD {
                type filter hook forward priority filter; policy drop;
                counter packets 0 bytes 0 jump DOCKER-USER
                counter packets 0 bytes 0 jump DOCKER-ISOLATION-STAGE-1
                oifname "docker0" ct state related,established counter packets 0 bytes 0 accept
                oifname "docker0" counter packets 0 bytes 0 jump DOCKER
                iifname "docker0" oifname != "docker0" counter packets 0 bytes 0 accept
                iifname "docker0" oifname "docker0" counter packets 0 bytes 0 accept
        }

        chain DOCKER-USER {
                counter packets 0 bytes 0 return
        }
}
table inet filter {
        chain input {
                type filter hook input priority filter; policy accept;
                tcp dport 8080 drop
        }
}
```

### Запустите веб сервер на питоне и продемонстрируйте работу вашего firewall при помощи tcpdump
Пробуем запустить сервер в течении 3 секунд
```bash
$ curl http://localhost:8080 --max-time 3
```
```bash
curl: (28) Connection timed out after 3001 milliseconds
```
Запустим мониторинг
```bash
$ sudo tcpdump -ni any -n tcp port 8080 -vvv
```
В другом терминале запустим
```bash
$ curl -v http://192.168.168.14.88:8080
```
В первом терминале видим 
```bash
tcpdump: data link type LINUX_SLL2
tcpdump: listening on any, link-type LINUX_SLL2 (Linux cooked v2), snapshot length 262144 bytes
23:00:52.459224 lo    In  IP (tos 0x0, ttl 64, id 64223, offset 0, flags [DF], proto TCP (6), length 60)
    192.168.14.88.40586 > 192.168.14.88.8080: Flags [S], cksum 0x9e2f (incorrect -> 0x7f59), seq 1205694487, win 65495, options [mss 65495,sackOK,TS val 2923170910 ecr 0,nop,wscale 7], length 0
23:00:53.474596 lo    In  IP (tos 0x0, ttl 64, id 64224, offset 0, flags [DF], proto TCP (6), length 60)
    192.168.14.88.40586 > 192.168.14.88.8080: Flags [S], cksum 0x9e2f (incorrect -> 0x7b60), seq 1205694487, win 65495, options [mss 65495,sackOK,TS val 2923171927 ecr 0,nop,wscale 7], length 0
23:00:55.492694 lo    In  IP (tos 0x0, ttl 64, id 64225, offset 0, flags [DF], proto TCP (6), length 60)
    192.168.14.88.40586 > 192.168.14.88.8080: Flags [S], cksum 0x9e2f (incorrect -> 0x737e), seq 1205694487, win 65495, options [mss 65495,sackOK,TS val 2923173945 ecr 0,nop,wscale 7], length 0
23:00:59.587391 lo    In  IP (tos 0x0, ttl 64, id 64226, offset 0, flags [DF], proto TCP (6), length 60)
    192.168.14.88.40586 > 192.168.14.88.8080: Flags [S], cksum 0x9e2f (incorrect -> 0x6380), seq 1205694487, win 65495, options [mss 65495,sackOK,TS val 2923178039 ecr 0,nop,wscale 7], length 0
23:01:07.780289 lo    In  IP (tos 0x0, ttl 64, id 64227, offset 0, flags [DF], proto TCP (6), length 60)
    192.168.14.88.40586 > 192.168.14.88.8080: Flags [S], cksum 0x9e2f (incorrect -> 0x4380), seq 1205694487, win 65495, options [mss 65495,sackOK,TS val 2923186231 ecr 0,nop,wscale 7], length 0
23:01:23.906785 lo    In  IP (tos 0x0, ttl 64, id 64228, offset 0, flags [DF], proto TCP (6), length 60)
    192.168.14.88.40586 > 192.168.14.88.8080: Flags [S], cksum 0x9e2f (incorrect -> 0x0480), seq 1205694487, win 65495, options [mss 65495,sackOK,TS val 2923202359 ecr 0,nop,wscale 7], length 0
23:01:56.679686 lo    In  IP (tos 0x0, ttl 64, id 64229, offset 0, flags [DF], proto TCP (6), length 60)
    192.168.14.88.40586 > 192.168.14.88.8080: Flags [S], cksum 0x9e2f (incorrect -> 0x847a), seq 1205694487, win 65495, options [mss 65495,sackOK,TS val 2923235132 ecr 0,nop,wscale 7], length 0
```
Вывод второго терминала
```bash
telnet: Unable to connect to remote host: Время ожидания соединения истекло
DNS fwd/rev mismatch: debian12 != debian12.myguest.virtualbox.org
debian12 [192.168.14.88] 8080 (http-alt) : Connection timed out
```
Происходит попытка установить соединения, но она блокируется firewall'ом

## Аппаратное ускорение сетевого трафика (offloading) (15 баллов)

### С помощью ethtool исследуйте offload возможности вашего сетевого адаптера

Проверим offload возможности
```bash
sudo ethtool -k enp0s3
```
```bash
Features for enp0s3:
rx-checksumming: off
tx-checksumming: on
        tx-checksum-ipv4: off [fixed]
        tx-checksum-ip-generic: on
        tx-checksum-ipv6: off [fixed]
        tx-checksum-fcoe-crc: off [fixed]
        tx-checksum-sctp: off [fixed]
scatter-gather: on
        tx-scatter-gather: on
        tx-scatter-gather-fraglist: off [fixed]
tcp-segmentation-offload: on
        tx-tcp-segmentation: on
        tx-tcp-ecn-segmentation: off [fixed]
        tx-tcp-mangleid-segmentation: off
        tx-tcp6-segmentation: off [fixed]
generic-segmentation-offload: on
generic-receive-offload: on
large-receive-offload: off [fixed]
rx-vlan-offload: on
tx-vlan-offload: on [fixed]
ntuple-filters: off [fixed]
receive-hashing: off [fixed]
highdma: off [fixed]
rx-vlan-filter: on [fixed]
vlan-challenged: off [fixed]
tx-lockless: off [fixed]
netns-local: off [fixed]
tx-gso-robust: off [fixed]
tx-fcoe-segmentation: off [fixed]
tx-gre-segmentation: off [fixed]
tx-gre-csum-segmentation: off [fixed]
tx-ipxip4-segmentation: off [fixed]
tx-ipxip6-segmentation: off [fixed]
tx-udp_tnl-segmentation: off [fixed]
tx-udp_tnl-csum-segmentation: off [fixed]
tx-gso-partial: off [fixed]
tx-tunnel-remcsum-segmentation: off [fixed]
tx-sctp-segmentation: off [fixed]
tx-esp-segmentation: off [fixed]
tx-udp-segmentation: off [fixed]
tx-gso-list: off [fixed]
fcoe-mtu: off [fixed]
tx-nocache-copy: off
loopback: off [fixed]
rx-fcs: off
rx-all: off
tx-vlan-stag-hw-insert: off [fixed]
rx-vlan-stag-hw-parse: off [fixed]
rx-vlan-stag-filter: off [fixed]
l2-fwd-offload: off [fixed]
hw-tc-offload: off [fixed]
esp-hw-offload: off [fixed]
esp-tx-csum-hw-offload: off [fixed]
rx-udp_tunnel-port-offload: off [fixed]
tls-hw-tx-offload: off [fixed]
tls-hw-rx-offload: off [fixed]
rx-gro-hw: off [fixed]
tls-hw-record: off [fixed]
rx-gro-list: off
macsec-hw-offload: off [fixed]
rx-udp-gro-forwarding: off
hsr-tag-ins-offload: off [fixed]
hsr-tag-rm-offload: off [fixed]
hsr-fwd-offload: off [fixed]
hsr-dup-offload: off [fixed]
```

### Покажите включён ли TCP segmentation offload
```bash
$ sudo ethtool -k enp0s3 | grep tcp-segmentation-offload
```
```bash
tcp-segmentation-offload: on
```
### Объясните, какую задачу решает TCP segmentation offload

Основная задача, которую решает TSO - снижение нагрузки на центральный процессор при передаче крупных данных через сеть. Без TSO, когда приложение хочет отправить большой блок данных, ОС должна выполнить всю работу по подготовке сетевых пакетов: разбить данные на сегменты размером с MTU, для каждого сегмента рассчитать TCP контрольную сумму, создать заголовки и отправить каждый пакет отдельно. Это создает значительную нагрузку на CPU, поскольку для одного большого блока данных приходится выполнять десятки однотипных операций.

TSO переносит эти задачи с CPU на сетевой адаптер. При включенном TSO операционная система передает сетевой карте один большой буфер данных, а адаптер самостоятельно выполняет сегментацию - разбивает данные на пакеты соответствующего размера, рассчитывает контрольные суммы для каждого сегмента и добавляет необходимые заголовки. Это значительно разгружает процессор, поскольку вместо множества операций с маленькими пакетами система выполняет одну операцию с большим буфером.

Решаемые задачи включают повышение общей пропускной способности системы, снижение загрузки CPU при сетевых операциях, уменьшение количества прерываний и улучшение энергоэффективности. TSO особенно важно в высокоскоростных сетях, где объем обрабатываемых данных может создавать существенную нагрузку на систему без аппаратного ускорения.