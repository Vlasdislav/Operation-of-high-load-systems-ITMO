# Linux Архитектура и файловые системы

## Задание 1. Kernel and Module Inspection (15 баллов)
 
### Продемонстрировать версию ядра вашей ОС.
```bash
$ uname -r
```
```
6.1.0-11-amd64
```

Версия ядра: **`6.1.0-11-amd64`**

**Краткая расшифровка:**
- **`6.1.0`** — версия ядра Linux (мажор.минор.патч)
- **`-11`** — номер сборки дистрибутива (Debian)
- **`amd64`** — архитектура процессора (x86-64)

### Показать все загруженные модули ядра.
```bash
$ lsmod
```
```
Module                  Size  Used by
xt_conntrack           16384  1
nft_chain_nat          16384  3
xt_MASQUERADE          20480  1
nf_nat                 57344  2 nft_chain_nat,xt_MASQUERADE
nf_conntrack_netlink    57344  0
nf_conntrack          188416  4 xt_conntrack,nf_nat,nf_conntrack_netlink,xt_MASQUERADE
nf_defrag_ipv6         24576  1 nf_conntrack
nf_defrag_ipv4         16384  1 nf_conntrack
xfrm_user              53248  1
xfrm_algo              16384  1 xfrm_user
xt_addrtype            16384  2
nft_compat             20480  4
nf_tables             290816  57 nft_compat,nft_chain_nat
libcrc32c              16384  3 nf_conntrack,nf_nat,nf_tables
nfnetlink              20480  4 nft_compat,nf_conntrack_netlink,nf_tables
br_netfilter           32768  0
bridge                311296  1 br_netfilter
stp                    16384  1 bridge
llc                    16384  2 bridge,stp
snd_seq_dummy          16384  0
snd_hrtimer            16384  1
snd_seq                90112  7 snd_seq_dummy
snd_seq_device         16384  1 snd_seq
intel_rapl_msr         20480  0
intel_rapl_common      32768  1 intel_rapl_msr
intel_pmc_core         53248  0
ghash_clmulni_intel    16384  0
sha512_ssse3           49152  0
sha512_generic         16384  1 sha512_ssse3
snd_intel8x0           49152  2
snd_ac97_codec        176128  1 snd_intel8x0
aesni_intel           393216  0
ac97_bus               16384  1 snd_ac97_codec
crypto_simd            16384  1 aesni_intel
cryptd                 28672  2 crypto_simd,ghash_clmulni_intel
rapl                   20480  0
rfkill                 36864  1
snd_pcm               159744  3 snd_intel8x0,snd_ac97_codec
qrtr                   49152  4
overlay               159744  0
snd_timer              49152  3 snd_seq,snd_hrtimer,snd_pcm
joydev                 28672  0
snd                   126976  11 snd_seq,snd_seq_device,snd_intel8x0,snd_timer,snd_ac97_codec,snd_pcm
soundcore              16384  1 snd
pcspkr                 16384  0
vboxguest              49152  0
ac                     20480  0
evdev                  28672  10
serio_raw              20480  0
sg                     40960  0
binfmt_misc            24576  1
loop                   32768  0
fuse                  176128  5
efi_pstore             16384  0
msr                    16384  0
parport_pc             40960  0
ppdev                  24576  0
dm_mod                184320  0
lp                     20480  0
parport                73728  3 parport_pc,lp,ppdev
configfs               57344  1
ip_tables              36864  0
x_tables               61440  5 xt_conntrack,nft_compat,xt_addrtype,ip_tables,xt_MASQUERADE
autofs4                53248  2
ext4                  983040  1
crc16                  16384  1 ext4
mbcache                16384  1 ext4
jbd2                  167936  1 ext4
crc32c_generic         16384  0
hid_generic            16384  0
usbhid                 65536  0
hid                   155648  2 usbhid,hid_generic
vmwgfx                376832  3
sd_mod                 65536  3
t10_pi                 16384  1 sd_mod
drm_ttm_helper         16384  1 vmwgfx
ttm                    94208  2 vmwgfx,drm_ttm_helper
crc64_rocksoft         20480  1 t10_pi
crc64                  20480  1 crc64_rocksoft
crc_t10dif             20480  1 t10_pi
sr_mod                 28672  0
cdrom                  81920  1 sr_mod
crct10dif_generic      16384  0
ata_generic            16384  0
drm_kms_helper        204800  1 vmwgfx
ahci                   49152  2
ata_piix               45056  0
libahci                49152  1 ahci
ohci_pci               20480  0
drm                   614400  7 vmwgfx,drm_kms_helper,drm_ttm_helper,ttm
ehci_pci               20480  0
ohci_hcd               61440  1 ohci_pci
ehci_hcd              102400  1 ehci_pci
crct10dif_pclmul       16384  1
crct10dif_common       16384  3 crct10dif_generic,crc_t10dif,crct10dif_pclmul
crc32_pclmul           16384  0
libata                401408  4 ata_piix,libahci,ahci,ata_generic
crc32c_intel           24576  3
psmouse               184320  0
scsi_mod              286720  4 sd_mod,libata,sg,sr_mod
usbcore               348160  5 ohci_hcd,ehci_pci,usbhid,ehci_hcd,ohci_pci
i2c_piix4              28672  0
usb_common             16384  3 ohci_hcd,usbcore,ehci_hcd
e1000                 163840  0
scsi_common            16384  4 scsi_mod,libata,sg,sr_mod
battery                28672  0
video                  65536  0
wmi                    36864  1 video
button                 24576  0
```

### Отключить автозагрузку модуля cdrom.

Проверим модуль - модуль загружен
```bash
$ lsmod | grep cdrom
```
```
cdrom                  81920  1 sr_mod
```
Создадим файл конфигурации, чтобы добавить модуль в blacklist.
```bash
$ sudo nano /etc/modprobe.d/blacklist-cdrom.conf
```
Запишем в него:
```
blacklist cdrom
blacklist sr_mod
```

Обновим initramfs
```bash
$ sudo update-initramfs -u
```
```
update-initramfs: Generating /boot/initrd.img-6.1.0-11-amd64
```
Обновим систему
```
$ sudo reboot
```
Посмотрим загружен ли модуль сейчас
```
$ lsmod | grep cdrom
```
```
<пусто>
```

### Найти и описать конфигурацию ядра (файл конфигурации, параметр CONFIG_XFS_FS).
```bash
$ grep CONFIG_XFS_FS /boot/config-$(uname -r)
```
```
CONFIG_XFS_FS=m
```
`CONFIG_XFS_FS=m` (module) означает, что поддержка файловой системы XFS собрана как загружаемый модуль ядра.

## Задание 2. Наблюдение за VFS (20 баллов)
 

### Используйте strace для анализа команды `cat  /etc/os-release > /dev/null`.

Для этого запустите strace -e trace=openat,read,write,close cat/etc/os-release > /dev/null

Описать открываемый и читаемый файл, объяснить отсутствие записывающих вызовов в выводе.

---

Воспользуемся запуском с фильтром по системным файлам
```bash
$ strace -e openat,read,write,close cat /etc/os-release > /dev/null
```
Фильтр оставляет только самую суть файловых операций
```
openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
close(3)                                = 0
openat(AT_FDCWD, "/lib/x86_64-linux-gnu/libc.so.6", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF\2\1\1\3\0\0\0\0\0\0\0\0\3\0>\0\1\0\0\0\220s\2\0\0\0\0\0"..., 832) = 832
close(3)                                = 0
openat(AT_FDCWD, "/usr/lib/locale/locale-archive", O_RDONLY|O_CLOEXEC) = 3
close(3)                                = 0
openat(AT_FDCWD, "/etc/os-release", O_RDONLY) = 3
read(3, "PRETTY_NAME=\"Debian GNU/Linux 12"..., 131072) = 267
write(1, "PRETTY_NAME=\"Debian GNU/Linux 12"..., 267) = 267
read(3, "", 131072)                     = 0
close(3)                                = 0
close(1)                                = 0
close(2)                                = 0
+++ exited with 0 +++
```
**Описание:**
- Файл `/etc/os-release` системный, тектовый файл, содержащий метаданные об операционной системе. Тип доступа `O_RDONLY` (только для чтения). Размер файла 267 байт. Для операции чтения используется файловый дескриптор 3.
- Записывающий вызов присутствует в выводе `write(1, ..., 267) = 267`. Однако данные не отображаются и не сохраняются по причине перенаправление вывода: оператор `> /dev/null` в команде перенаправляет стандартный вывод (`stdout`, дескриптор 1) в специальное устройство `/dev/null` - это виртуальное устройство - "черная дыра"

## Задание 3. LVM Management (40 баллов)
 

### Добавить к своей виртуальной машине  диск `/dev/sdb` размером 2GB.
```bash
$ lsblk
```
```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   40G  0 disk 
├─sda1   8:1    0   39G  0 part /
├─sda2   8:2    0    1K  0 part 
└─sda5   8:5    0  975M  0 part [SWAP]
sdb      8:16   0    2G  0 disk
```

### Создать раздел на `/dev/sdb`, используя fdisk или parted.
```bash
$ sudo fdisk /dev/sdb
```
```
Добро пожаловать в fdisk (util-linux 2.38.1).
Изменения останутся только в памяти до тех пор, пока вы не решите записать их.
Будьте внимательны, используя команду write.

Устройство не содержит стандартной таблицы разделов.
Created a new DOS (MBR) disklabel with disk identifier 0x26ccefc3.

Команда (m для справки): n
Тип раздела
   p   основной (0 primary, 0 extended, 4 free)
   e   расширенный (контейнер для логических разделов)
Выберите (по умолчанию - p):
Номер раздела (1-4, default 1):
Первый сектор (2048-4194303, default 2048): 
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-4194303, default 4194303): 

Создан новый раздел 1 с типом 'Linux' и размером 2 GiB.

Команда (m для справки): w
Таблица разделов была изменена.
Вызывается ioctl() для перечитывания таблицы разделов.
Синхронизируются диски.
```
Проверка, что раздел создался
```bash
$ lsblk
```
```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   40G  0 disk 
├─sda1   8:1    0   39G  0 part /
├─sda2   8:2    0    1K  0 part 
└─sda5   8:5    0  975M  0 part [SWAP]
sdb      8:16   0    2G  0 disk 
└─sdb1   8:17   0    2G  0 part
```

### Создать Physical Volume (PV) на этом разделе.
```bash
$ sudo pvcreate /dev/sdb1
```
```
  Physical volume "/dev/sdb1" successfully created.
```
Проверка
```bash
$ sudo pvdisplay
```
```
  "/dev/sdb1" is a new physical volume of "<2,00 GiB"
  --- NEW Physical volume ---
  PV Name               /dev/sdb1
  VG Name               
  PV Size               <2,00 GiB
  Allocatable           NO
  PE Size               0   
  Total PE              0
  Free PE               0
  Allocated PE          0
  PV UUID               kFnY8E-ZHEK-qfks-Geg2-8Eia-MhXx-pMjdfQ
```

### Создать Volume Group (VG) с именем vg_highload.
```bash
$ sudo vgcreate vg_highload /dev/sdb1
```
```
  Volume group "vg_highload" successfully created
```
Проверка
```bash
$ sudo vgdisplay
```
```
  --- Volume group ---
  VG Name               vg_highload
  System ID             
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  1
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                0
  Open LV               0
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               <2,00 GiB
  PE Size               4,00 MiB
  Total PE              511
  Alloc PE / Size       0 / 0   
  Free  PE / Size       511 / <2,00 GiB
  VG UUID               bta7hU-RUn1-pxec-kPHA-Fe06-cjWe-gS4w33
```

### Создать два Logical Volume (LV): data_lv (1200 MiB) и logs_lv (оставшееся место).
```bash
$ sudo lvcreate -L 1200M -n data_lv vg_highload
```
```
  Logical volume "data_lv" created.
```
```bash
$ sudo lvcreate -l 100%FREE -n logs_lv vg_highload
```
```
  Logical volume "logs_lv" created.
```
Проверка
```bash
$ sudo lvdisplay
```
```
  --- Logical volume ---
  LV Path                /dev/vg_highload/data_lv
  LV Name                data_lv
  VG Name                vg_highload
  LV UUID                EKbEDA-XHql-CzQ8-L5v0-33dM-P3ZM-2CzkqW
  LV Write Access        read/write
  LV Creation host, time debian12, 2025-10-02 00:42:11 +0000
  LV Status              available
  # open                 0
  LV Size                1,17 GiB
  Current LE             300
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     256
  Block device           254:0
   
  --- Logical volume ---
  LV Path                /dev/vg_highload/logs_lv
  LV Name                logs_lv
  VG Name                vg_highload
  LV UUID                C8z1nH-jFZE-9nVL-wyzy-NuDo-OFjB-AFrlHt
  LV Write Access        read/write
  LV Creation host, time debian12, 2025-10-02 00:43:15 +0000
  LV Status              available
  # open                 0
  LV Size                844,00 MiB
  Current LE             211
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     256
  Block device           254:1
```
### Отформатировать data_lv как ext4 и примонтировать в `/mnt/app_data`.
```bash
$ sudo mkfs.ext4 /dev/vg_highload/data_lv
```     
```
mke2fs 1.47.0 (5-Feb-2023)
Creating filesystem with 307200 4k blocks and 76800 inodes
Filesystem UUID: 793c9eb4-0be2-431a-9fd9-ae279024e070
Superblock backups stored on blocks: 
        32768, 98304, 163840, 229376, 294912

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (8192 blocks): done
Writing superblocks and filesystem accounting information: done
```

Создаем точку монтирования
```bash
$ sudo mkdir -p /mnt/app_data
```
Монтируем
```bash
$ sudo mount /dev/vg_highload/data_lv /mnt/app_data
```
Проверка
```bash
$ df -Th
```
```
Файловая система                Тип      Размер Использовано  Дост Использовано% Cмонтировано в
udev                            devtmpfs   1,9G            0  1,9G            0% /dev
tmpfs                           tmpfs      382M         1,1M  381M            1% /run
/dev/sda1                       ext4        39G          15G   22G           41% /
tmpfs                           tmpfs      1,9G          64M  1,9G            4% /dev/shm
tmpfs                           tmpfs      5,0M         8,0K  5,0M            1% /run/lock
tmpfs                           tmpfs      382M          84K  382M            1% /run/user/1000
/dev/mapper/vg_highload-data_lv ext4       1,2G          24K  1,1G            1% /mnt/app_data
```

### Отформатировать logs_lv как xfs и примонтировать в `/mnt/app_logs`.
```bash
$ sudo mkfs.xfs /dev/vg_highload/logs_lv
```
```
meta-data=/dev/vg_highload/logs_lv isize=512    agcount=4, agsize=54016 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=1 inobtcount=1 nrext64=0
data     =                       bsize=4096   blocks=216064, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=16384, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
```
Создаем точку монтирования  
```bash
$ sudo mkdir -p /mnt/app_logs
```
Монтируем
```bash
$ sudo mount /dev/vg_highload/logs_lv /mnt/app_logs
```
Проверка
```bash
$ df -Th
```
```
Файловая система                Тип      Размер Использовано  Дост Использовано% Cмонтировано в
udev                            devtmpfs   1,9G            0  1,9G            0% /dev
tmpfs                           tmpfs      382M         1,1M  381M            1% /run
/dev/sda1                       ext4        39G          15G   22G           41% /
tmpfs                           tmpfs      1,9G          74M  1,8G            4% /dev/shm
tmpfs                           tmpfs      5,0M         8,0K  5,0M            1% /run/lock
tmpfs                           tmpfs      382M          84K  382M            1% /run/user/1000
/dev/mapper/vg_highload-data_lv ext4       1,2G          24K  1,1G            1% /mnt/app_data
/dev/mapper/vg_highload-logs_lv xfs        780M          38M  743M            5% /mnt/app_logs
```

## Задание 4. Использование pseudo filesystem (25 баллов)

### Извлечь из `/proc` модель CPU и объём памяти (KiB).
Извлекаем модель CPU
```bash
$ cat /proc/cpuinfo | grep -E 'processor|model name'
```
```
processor       : 0
model name      : 11th Gen Intel(R) Core(TM) i3-1115G4 @ 3.00GHz
```
Извлекаем модель памяти
```bash
$ cat /proc/meminfo | grep "MemTotal"
```
```
MemTotal:        3911500 kB
```

### Используя `/proc/$$/status`, найдите Parent Process ID (PPid) вашего текущего shell. что означает $$ ?
PPid текущего shell
```bash
$ cat /proc/$$/status | grep PPid
```
```
PPid:   2492
```
PID текущего shell
```bash
$ echo $$
```
```
2593
```
`$$` — это специальная переменная в Linux/Unix shell, которая содержит PID (Process ID) текущего shell-процесса.

### Определить настройки I/O scheduler для основного диска `/dev/sda`.
```bash
$ cat /sys/block/sda/queue/scheduler
```
```
[mq-deadline] none
```
[*] — текущий активный планировщик \
`mq-deadline` — это I/O планировщик, оптимизированный для современных SSD и NVMe дисков. Предотвращение "голодания" запросов через систему дедлайнов (сроков)

### Определить размер MTU для основного сетевого интерфейса (например, eth0 или ens33).
Хотим узнать имя основного интерфейса и его MTU
```bash
$ ip link show
```
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 08:00:27:0a:d8:a9 brd ff:ff:ff:ff:ff:ff
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN mode DEFAULT group default 
    link/ether 02:42:53:dd:ae:8e brd ff:ff:ff:ff:ff:ff
```
**Основной сетевой интерфейс:**
- Интерфейс: `enp0s3`
- MTU: `1500`
- Состояние: `UP` (активен)
- MAC-адрес: `08:00:27:0a:d8:a9`
