# Linux работа с памятью и процессами

## Задание 1. Systemd (25 баллов)

### Создайте bash-скрипт `/usr/local/bin/homework_service.sh`

Создаем bash-скрипт `/usr/local/bin/homework_service.sh`, даем ему права на исполненение. Выводим содержимое скрипта, чтобы убедится, что все записалось корректно
```bash
$ sudo nano /usr/local/bin/homework_service.sh
$ sudo chmod +x /usr/local/bin/homework_service.sh
$ sudo cat /usr/local/bin/homework_service.sh
```
Содержимое bash-скрипта `/usr/local/bin/homework_service.sh`
```bash
#!/bin/bash

echo "My custom service has started."

while true; do

  echo "Service heartbeat: $(date)" >> /tmp/homework_service.log

  sleep 15

done
```

### Создайте systemd unit файл для скрипта, который бы переживал любые обновления системы. Убедитесь, что сервис сам перезапускается в случае падения через 15 секунд.

Создали и вывели содержимое `systemd unit`
```bash
$ sudo nano /etc/systemd/system/homework.service
$ sudo cat /etc/systemd/system/homework.service
```
Содержимое `systemd unit`
```bash
[Service]
ExecStart=/usr/local/bin/homework_service.sh
Restart=always
RestartSec=15

[Install]
WantedBy=multi-user.target
```
- `ExecStart` — что запускать
- `Restart` — когда перезапускаться
- `RestartSec` — ожидание времени перед перезапуском
- `WantedBy=multi-user.target` — чтобы сервис запускался при загрузке

Перезагружаем system
```bash
$ sudo systemctl daemon-reload
```

### Запустите сервис и убедитесь, что он работает.

Запускаем сервис и проверяем, что он работает
```bash
$ sudo systemctl start homework.service
$ sudo systemctl status homework.service
```
Вывод статуса

```bash
● homework.service
     Loaded: loaded (/etc/systemd/system/homework.service; enabled; preset: enabled)
     Active: active (running) since Thu 2025-10-09 02:13:55 UTC; 1min 15s ago
   Main PID: 8902 (homework_servic)
      Tasks: 2 (limit: 4504)
     Memory: 656.0K
        CPU: 32ms
     CGroup: /system.slice/homework.service
             ├─8902 /bin/bash /usr/local/bin/homework_service.sh
             └─9260 sleep 15

окт 09 02:13:55 debian12 systemd[1]: Stopped homework.service.
окт 09 02:13:55 debian12 systemd[1]: Started homework.service.
окт 09 02:13:55 debian12 homework_service.sh[8902]: My custom service has started.
```
Убедимся, что сервис сам перезапускается. Убиваем процесс.

```bash
$ sudo pkill -f homework_service.sh
```
Сразу проверяем статус

```bash
$ sudo systemctl status homework.service
```

Мертв

```bash
● homework.service
     Loaded: loaded (/etc/systemd/system/homework.service; enabled; preset: enabled)
     Active: activating (auto-restart) since Thu 2025-10-09 02:38:34 UTC; 3s ago
    Process: 10423 ExecStart=/usr/local/bin/homework_service.sh (code=killed, signal=TERM)
   Main PID: 10423 (code=killed, signal=TERM)
        CPU: 92ms

окт 09 02:38:34 debian12 systemd[1]: homework.service: Deactivated successfully.
```

Проверяем еще раз спустя хотя бы 15 секунд

```bash
$ sudo systemctl status homework.service
```

Ожил

```bash
● homework.service
     Loaded: loaded (/etc/systemd/system/homework.service; enabled; preset: enabled)
     Active: active (running) since Thu 2025-10-09 02:38:49 UTC; 3s ago
   Main PID: 10622 (homework_servic)
      Tasks: 2 (limit: 4504)
     Memory: 556.0K
        CPU: 7ms
     CGroup: /system.slice/homework.service
             ├─10622 /bin/bash /usr/local/bin/homework_service.sh
             └─10624 sleep 15

окт 09 02:38:49 debian12 systemd[1]: Stopped homework.service.
```

Проверим логи. Видим, что между 3 и 4 строчкой >15 секунд (между остальными ровно 15). Заметим, что логи продолжили писаться после перезапуска
```bash
Service heartbeat: Чт 09 окт 2025 02:37:57 UTC
Service heartbeat: Чт 09 окт 2025 02:38:12 UTC
Service heartbeat: Чт 09 окт 2025 02:38:27 UTC
Service heartbeat: Чт 09 окт 2025 02:38:49 UTC
Service heartbeat: Чт 09 окт 2025 02:39:04 UTC
Service heartbeat: Чт 09 окт 2025 02:39:19 UTC
```

### Используя `systemd-analyze`, покажите топ-5 systemd unit'ов стартующих дольше всего.

```bash
$ systemd-analyze blame | head -5
```

```bash
20.969s man-db.service
13.490s plymouth-quit-wait.service
 7.314s fwupd-refresh.service
 4.828s docker.service
 3.166s apt-daily-upgrade.service
```

## Задание 2. Межпроцессное взаимодействие (IPC) с разделяемой памятью (20 баллов)

### Создайте шареную память

```bash
$ sudo nano shm_creator.c
$ sudo cat shm_creator.c
```
```c
#include <stdio.h>

#include <stdlib.h>

#include <sys/ipc.h>

#include <sys/shm.h>

#include <unistd.h>
 

int main() {

    key_t key = ftok("homework_key", 65); // Generate a unique key

    int shmid = shmget(key, 1024, 0666|IPC_CREAT); // Create 1KB segment

    if (shmid == -1) {

        perror("shmget");

        exit(1);

    }

    printf("Shared memory segment created.\n");

    printf("ID: %d\nKey: 0x%x\n", shmid, key);

    printf("Run 'ipcs -m' to see it. Process will exit in 60 seconds...\n");

    sleep(60);

    shmctl(shmid, IPC_RMID, NULL); // Clean up

    printf("Shared memory segment removed.\n");

    return 0;

}
```

### Скомпилируйте и запустите

Компиляция и запуск
```bash
$ gcc shm_creator.c -o shm_creator
$ touch homework_key
$ ./shm_creator
```
Вывод программы
```bash
Shared memory segment created.
ID: 294966
Key: 0x4101a158
Run 'ipcs -m' to see it. Process will exit in 60 seconds...
Shared memory segment removed.
```

### Пока программа запущена (60 секунд), проанализируйте вывод:

В соседнем терминале запустаем `ipcs -m`. Обратим внимание на  nattch (number of attached processes)

```bash
$ ipcs -m
```
```bash

------ Сегменты совм. исп. памяти --------
ключ   shmid      владелец права байты nattch     состояние
0x4101a158 294966     stas       666        1024       0                     
```
**Ключевые параметры:**
- `ключ 0x4101a158` — уникальный идентификатор сегмента
- `shmid 294966` — ID сегмента разделяемой памяти
- `владелец stas` — пользователь, создавший сегмент
- `права 666` — права доступа (rw-rw-rw-)
- `байты 1024` — размер сегмента (1 KB)
- `nattch 0` — количество присоединенных процессов

## Задание 3. Анализ памяти процессов (VSZ vs RSS) (20 баллов)

### Откройте 1 окно терминала и запустите питон скрипт, который запрашивает 250 MiB памяти и держит ее 2 минуты

```bash
python3 -c "print('Allocating memory...'); a = 'X' * (250 * 1024 * 1024); import time; print('Memory allocated. Sleeping...'); time.sleep(120);"
```

### Пока скрипт запущен, откройте вторую вкладку, найдите там PID запущенного скрипта и проанализируйте использование RSS и VSZ

Найдем PID запущенного скрипта
```bash
$ ps aux | grep python3
```
Находим PID = 13094
```bash
stas        1833  0.0  0.4  61952 15724 tty2     S+   00:59   0:00 /usr/bin/python3 /usr/share/system-config-printer/applet.py
stas       13094  2.0  6.7 273436 263732 pts/2   S+   03:09   0:00 python3 -c print('Allocating memory...'); a = 'X' * (250 * 1024 * 1024); import time; print('Memory allocated. Sleeping...'); time.sleep(120);
stas       13148  0.0  0.0   7324  2132 pts/1    S+   03:09   0:00 grep python3
```
Запускаем
```bash
$ ps -o pid,user,%mem,rss,vsz,comm -p 13094
```
Получаем
```bash
    PID USER     %MEM   RSS    VSZ COMMAND
  13094 stas      6.7 263732 273436 python3
```

### Объясните почему vsz больше rss, и почему rss далеко не 0

**VSZ (Virtual Memory Size)** — это вся виртуальная память, которую процесс запросил у ядра:
- Включает: код программы, библиотеки, стек, куча, разделяемые библиотеки
- Python интерпретатор + стандартные библиотеки
- Наша строка 250 MB

**RSS (Resident Set Size)** — это физическая память, реально находящаяся в ОЗУ:
- Python интерпретатор и библиотеки (частично в RAM)
- Наша строка 250MB полностью в RAM (так как мы ее активно используем)

**RSS не 0**, потому что:
1. **Строка 250MB** действительно выделена в физической памяти
2. **Python держит данные в RAM** — строка находится в куче процесса
3. **Система не вытесняет память** — процесс активен (`S+` статус)

## Задание 4. NUMA и cgroups (35 баллов)

### Продемонстрируйте количество NUMA нод на вашем сервере и количество памяти для каждой NUMA ноды

```bash
$ numactl --hardware
```
```bash
available: 1 nodes (0)
node 0 cpus: 0
node 0 size: 3819 MB
node 0 free: 264 MB
node distances:
node   0 
  0:  10
```

### Убедитесь что вы можете ограничивать работу процессов при помощи `systemd`

Запустим
```bash
$ sudo systemd-run --unit=highload-stress-test --slice=testing.slice \

--property="MemoryMax=150M" \

--property="CPUWeight=100" \

stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s
```
Получаем, что `systemd` создал и запустил службу
```bash
Running as unit: highload-stress-test.service
```

### Будет ли работать тест если мы запрашиваем 300М оперативной памяти, а ограничивыем 150М?

Проверим
```bash
$ sudo systemctl status highload-stress-test.service
```
Нет, тест не будет работать
```bash
× highload-stress-test.service - /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s
     Loaded: loaded (/run/systemd/transient/highload-stress-test.service; transient)
  Transient: yes
     Active: failed (Result: oom-kill) since Thu 2025-10-09 03:33:31 UTC; 4min 47s ago
   Duration: 6.948s
    Process: 16457 ExecStart=/usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s (code=killed, signal=TERM)
   Main PID: 16457 (code=killed, signal=TERM)
        CPU: 4.346s

окт 09 03:33:24 debian12 systemd[1]: Started highload-stress-test.service - /usr/bin/stress --cpu 1 --vm 1 --vm-bytes 300M --timeout 30s.
окт 09 03:33:24 debian12 stress[16457]: stress: info: [16457] dispatching hogs: 1 cpu, 0 io, 1 vm, 0 hdd
окт 09 03:33:31 debian12 systemd[1]: highload-stress-test.service: A process of this unit has been killed by the OOM killer.
lines 1-12
```

- `Active: failed (Result: oom-kill)` — процесс убит OOM killer
- `A process of this unit has been killed by the OOM killer` — явное указание на ограничение памяти

### В соседней вкладке проследите за `testing.slice` при помощи `systemd-cgls`. Привысило ли использование памяти 150М? Что происходит с процессом при превышении? Попробуйте использовать разные значения

```bash
$ sudo systemctl status testing.slice
```

```bash
● testing.slice - Slice /testing
     Loaded: loaded
     Active: active since Thu 2025-10-09 03:33:24 UTC; 44min ago
      Tasks: 4
     Memory: 309.9M
        CPU: 1min 50.789s
     CGroup: /testing.slice
             ├─test-mem-1.service
             │ ├─21513 /usr/bin/stress --vm 1 --vm-bytes 200M --timeout 60s
             │ └─21514 /usr/bin/stress --vm 1 --vm-bytes 200M --timeout 60s
             └─test-mem-2.service
               ├─21518 /usr/bin/stress --vm 1 --vm-bytes 150M --timeout 60s
             │ ├─21513 /usr/bin/stress --vm 1 --vm-bytes 200M --timeout 60s
             │ └─21514 /usr/bin/stress --vm 1 --vm-bytes 200M --timeout 60s
             └─test-mem-2.service
               ├─21518 /usr/bin/stress --vm 1 --vm-bytes 150M --timeout 60s
               └─21519 /usr/bin/stress --vm 1 --vm-bytes 150M --timeout 60s

окт 09 04:13:38 debian12 stress[21057]: stress: info: [21057] dispatching hogs: 0 cpu, 0 io, 1 vm, 0 hdd
окт 09 04:13:47 debian12 stress[21077]: stress: info: [21077] dispatching hogs: 0 cpu, 0 io, 1 vm, 0 hdd
окт 09 04:14:08 debian12 stress[21057]: stress: info: [21057] successful run completed in 30s
окт 09 04:14:17 debian12 stress[21077]: stress: info: [21077] successful run completed in 30s
окт 09 04:14:56 debian12 stress[21238]: stress: info: [21238] dispatching hogs: 0 cpu, 0 io, 1 vm, 0 hdd
окт 09 04:15:02 debian12 stress[21284]: stress: info: [21284] dispatching hogs: 0 cpu, 0 io, 1 vm, 0 hdd
окт 09 04:15:26 debian12 stress[21238]: stress: info: [21238] successful run completed in 30s
окт 09 04:15:32 debian12 stress[21284]: stress: info: [21284] successful run completed in 30s
окт 09 04:17:29 debian12 stress[21513]: stress: info: [21513] dispatching hogs: 0 cpu, 0 io, 1 vm, 0 hdd
окт 09 04:17:29 debian12 stress[21518]: stress: info: [21518] dispatching hogs: 0 cpu, 0 io, 1 vm, 0 hdd
```

- `test-mem-1.service` — лимит 200Mb, запрашивает 200Mb
    - На грани лимита
    - Должен работать, но может быть нестабильным
    - Риск ООМ при пиковых нагрузках
- `test-mem-2.service` — лимит 300Mb, запрашивает 150Mb
    - В пределах лимита
    - Стабильная работа — есть запас по памяти

### Опишите что делает и для чего можно использовать MemoryMax and CPUWeight.

**MemoryMax** и **CPUWeight** - это параметры управления ресурсами в systemd через механизм control groups (cgroups). MemoryMax устанавливает абсолютный лимит на использование оперативной памяти для процесса или группы процессов. Когда процесс достигает этого лимита, он будет немедленно завершен OOM-killer'ом. Это полезно для предотвращения исчерпания памяти одним процессом и защиты системы от сбоев.

**CPUWeight** определяет относительный приоритет доступа к процессорному времени. Это не абсолютное ограничение, а вес в распределении CPU между конкурирующими процессами. Значения от 1 до 10000, где большее число означает высший приоритет. Когда система испытывает нагрузку на процессор, процессы с большим CPUWeight получат больше циклов CPU по сравнению с процессами с меньшим весом.

**MemoryMax** используется для гарантированного ограничения потребления памяти, что критично для стабильности системы. CPUWeight применяется для приоритизации важных сервисов над фоновыми задачами, обеспечивая отзывчивость критически важных приложений при высокой нагрузке на процессор.