# lesson_33
ДЗ. Статическая и динамическая маршрутизация, OSPF 

# Домашнее задание
OSPF

# Исполнитель
Павел Смирнов

# Цель
Цель:
Создать домашнюю сетевую лабораторию;
Научится настраивать протокол OSPF в Linux-based системах.

Описание/Пошаговая инструкция выполнения домашнего задания:
Для выполнения домашнего задания используйте методичку

Что нужно сделать?

- Поднять три виртуалки
- Объединить их разными vlan
- поднять OSPF между машинами на базе Quagga;
- изобразить ассиметричный роутинг;
- сделать один из линков "дорогим", но что бы при этом роутинг был симметричным.

# Среда выполнения
  VirtualBox 7.0.10, Vagrant 2.4.9, хост Windows-10, ВМ - Ubuntu 22.04,
  ВМ1 - router1, ВМ2 - router2, ВМ3 - router3

  Так как vargant запускает машины под Win10 настройка через ansible будет происходить с третьего сервера-absible (srv2 192.168.57.5, ansible 2.16.3). Плейбук прилагаю.
Для выполнения ssh подключений будут использоваться отдельно сгенерированная ключевая пара ansible_key, ansible_key.pub. Она должна находится, как радом с vagrantfile при создании вм, так и при настройки ansible, радом с плейбуком.

# Протокол выполнения

[- Router1](#router1)
[- Router2](#router2)
[- Router3](#router3)

Разворачиваем 3 виртуальные машины. Так как мы планируем настроить OSPF, все 3 виртуальные машины должны быть соединены между собой (разными VLAN), 
а также иметь одну (или несколько) доолнительных сетей, к которым, далее OSPF сформирует маршруты. Исходя из данных требований, мы можем нарисовать топологию сети:


<img width="593" height="484" alt="image" src="https://github.com/user-attachments/assets/1edd6dec-e7b0-4e9d-a815-953147e80c10" />

# router1

```
E:\Vagrant\ospf>vagrant ssh router1

***

vagrant@router1:~$ sudo -i
root@router1:~# apt update
Hit:1 http://archive.ubuntu.com/ubuntu jammy InRelease
Get:2 http://archive.ubuntu.com/ubuntu jammy-updates InRelease [128 kB]
Get:3 http://security.ubuntu.com/ubuntu jammy-security InRelease [129 kB]
Get:4 http://archive.ubuntu.com/ubuntu jammy-backports InRelease [127 kB]
Get:5 http://archive.ubuntu.com/ubuntu jammy/universe amd64 Packages [14.1 MB]
Get:6 http://security.ubuntu.com/ubuntu jammy-security/main amd64 Packages [3855 kB]

***

Get:40 http://security.ubuntu.com/ubuntu jammy-security/multiverse Translation-en [13.9 kB]
Get:41 http://security.ubuntu.com/ubuntu jammy-security/multiverse amd64 c-n-f Metadata [544 B]
Get:42 http://archive.ubuntu.com/ubuntu jammy-backports/multiverse amd64 c-n-f Metadata [116 B]
Fetched 50.0 MB in 13s (3985 kB/s)
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
325 packages can be upgraded. Run 'apt list --upgradable' to see them.
root@router1:~# apt install traceroute tcpdump net-tools
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following NEW packages will be installed:
  net-tools traceroute
The following packages will be upgraded:
  tcpdump

***

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@router1:~#
root@router1:~#
root@router1:~# systemctl stop ufw
root@router1:~# systemctl disable ufw
Synchronizing state of ufw.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install disable ufw
Removed /etc/systemd/system/multi-user.target.wants/ufw.service.
root@router1:~# curl -s https://deb.frrouting.org/frr/keys.asc | sudo apt-key add -
Warning: apt-key is deprecated. Manage keyring files in trusted.gpg.d instead (see apt-key(8)).
OK
root@router1:~# echo deb https://deb.frrouting.org/frr $(lsb_release -s -c) frr-stable > /etc/apt/sources.list.d/frr.list
root@router1:~# cat /etc/apt/sources.list.d/frr.list
deb https://deb.frrouting.org/frr jammy frr-stable
root@router1:~# apt update
Hit:1 http://archive.ubuntu.com/ubuntu jammy InRelease
Hit:2 http://archive.ubuntu.com/ubuntu jammy-updates InRelease

***

324 packages can be upgraded. Run 'apt list --upgradable' to see them.
W: https://deb.frrouting.org/frr/dists/jammy/InRelease: Key is stored in legacy trusted.gpg keyring (/etc/apt/trusted.gpg), see the DEPRECATION section in apt-key(8) for details.
root@router1:~#
root@router1:~#
root@router1:~# apt install frr frr-pythontools
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  libc-ares2 libpcre2-posix3 libyang3
Suggested packages:
  frr-doc

***

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@router1:~#
root@router1:~#
root@router1:~#
root@router1:~#
root@router1:~#
root@router1:~# echo "net.ipv4.conf.all.forwarding = 1" >> /etc/sysctl.conf
root@router1:~# sysctl net.ipv4.conf.all.forwarding=1
net.ipv4.conf.all.forwarding = 1
root@router1:~# sysctl net.ipv4.conf.all.forwarding
net.ipv4.conf.all.forwarding = 1
root@router1:~# nano /etc/frr//daemons
root@router1:~# root@router1:~#
root@router1:~#
root@router1:~# ip a | grep "inet "
    inet 127.0.0.1/8 scope host lo
    inet 10.0.2.15/24 metric 100 brd 10.0.2.255 scope global dynamic enp0s3
    inet 10.0.10.1/30 brd 10.0.10.3 scope global enp0s8
    inet 10.0.12.1/30 brd 10.0.12.3 scope global enp0s9
    inet 192.168.10.1/24 brd 192.168.10.255 scope global enp0s10
    inet 192.168.57.10/24 brd 192.168.57.255 scope global enp0s16
root@router1:~#
root@router1:~# vtysh

Hello, this is FRRouting (version 10.7.1).
Copyright 1996-2005 Kunihiro Ishiguro, et al.

router1# show interface brief
Interface       Status  VRF             Addresses
---------       ------  ---             ---------
enp0s3          up      default         10.0.2.15/24
                                        + fd17:625c:f037:2:44:a4ff:fe14:4581/64
enp0s8          up      default         10.0.10.1/30
                                        fe80::a00:27ff:fe14:f602/64
enp0s9          up      default         10.0.12.1/30
                                        fe80::a00:27ff:fe91:efa3/64
enp0s10         up      default         192.168.10.1/24
                                        fe80::a00:27ff:fec1:796/64
enp0s16         up      default         192.168.57.10/24
                                        fe80::a00:27ff:fece:75af/64
lo              up      default

router1# exit
root@router1:~#
root@router1:~# nano /etc/frr/frr.conf
root@router1:~# root@router1:~#
root@router1:~# cat /etc/frr/frr.conf
# default to using syslog. /etc/rsyslog.d/45-frr.conf places the log in
# /var/log/frr/frr.log
#
# Note:
# FRR's configuration shell, vtysh, dynamically edits the live, in-memory
# configuration while FRR is running. When instructed, vtysh will persist the
# live configuration to this file, overwriting its contents. If you want to
# avoid this, you can edit this file manually before starting FRR, or instruct
# vtysh to write configuration to a different file.
frr version 8.1
frr defaults traditional

hostname router1
log syslog informational
no ipv6 forwarding
service integrated-vtysh-config

interface enp0s8
 description r1-r2
 ip address 10.0.10.1/30
 ip ospf mtu-ignore
 ip ospf hello-interval 10
 ip ospf dead-interval 30

interface enp0s9
 description r1-r3
 ip address 10.0.12.1/30
 ip ospf mtu-ignore
 !ip ospf cost 45
 ip ospf hello-interval 10
 ip ospf dead-interval 30

interface enp0s10
 description net_router1
 ip address 192.168.10.1/24
 ip ospf mtu-ignore
 !ip ospf cost 45
 ip ospf hello-interval 10
 ip ospf dead-interval 30

router ospf
 router-id 1.1.1.1
 network 10.0.10.0/30 area 0
 network 10.0.12.0/30 area 0
 network 192.168.10.0/24 area 0
 neighbor 10.0.10.2
 neighbor 10.0.12.2

log file /var/log/frr/frr.log
default-information originate always
root@router1:~# ls -l /etc/frr/frr.conf
-rw-r----- 1 frr frr 1282 Dec 26 20:30 /etc/frr/frr.conf
root@router1:~#
root@router1:~# systemct restart frr
Command 'systemct' not found, did you mean:
  command 'systemctl' from deb systemd (249.11-0ubuntu3.21)
  command 'systemctl' from deb systemctl (1.4.4181-1.1)
Try: apt install <deb name>
root@router1:~#
root@router1:~#
root@router1:~# systemctl restart frr
root@router1:~# systemctl enable frr
Synchronizing state of frr.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable frr
root@router1:~# systemctl status frr
? frr.service - FRRouting
     Loaded: loaded (/lib/systemd/system/frr.service; enabled; vendor preset: enabled)
     Active: active (running) since Sat 2026-12-26 21:18:16 UTC; 27s ago
       Docs: https://frrouting.readthedocs.io/en/latest/setup.html
   Main PID: 4751 (watchfrr)
     Status: "FRR Operational"
      Tasks: 10 (limit: 1115)
     Memory: 20.1M
        CPU: 261ms
     CGroup: /system.slice/frr.service
             +-4751 /usr/lib/frr/watchfrr -d mgmtd zebra ospfd staticd
             +-4762 /usr/lib/frr/mgmtd -d -F traditional -A 127.0.0.1
             +-4764 /usr/lib/frr/zebra -d -F traditional -A 127.0.0.1 -s 90000000
             +-4769 /usr/lib/frr/ospfd -d -F traditional -A 127.0.0.1
             L-4772 /usr/lib/frr/staticd -d -F traditional -A 127.0.0.1

Dec 26 21:18:16 router1 ospfd[4769]: [VQK5M-9G0V1][EC 100663315] CPU starvation: {(event *)0x7ffe513879f0 ar>
Dec 26 21:18:16 router1 watchfrr[4751]: [QDG3Y-BY5TN] mgmtd state -> up : connect succeeded
Dec 26 21:18:16 router1 watchfrr[4751]: [QDG3Y-BY5TN] staticd state -> up : connect succeeded
Dec 26 21:18:16 router1 watchfrr[4751]: [QDG3Y-BY5TN] zebra state -> up : connect succeeded
Dec 26 21:18:16 router1 watchfrr[4751]: [QDG3Y-BY5TN] ospfd state -> up : connect succeeded
Dec 26 21:18:16 router1 watchfrr[4751]: [KWE5Q-QNGFC] all daemons up, doing startup-complete notify
Dec 26 21:18:16 router1 frrinit.sh[4740]:  * Started watchfrr
Dec 26 21:18:16 router1 systemd[1]: Started FRRouting.
Dec 26 21:18:25 router1 zebra[4764]: [SAPXX-HP5B5][EC 4043309108] Extended Error: failed to retrieve link se>
Dec 26 21:18:25 router1 zebra[4764]: [WVJCK-PPMGD][EC 4043309093] generic-netlink-cmd (NS 0) error: Operatio
root@router1:~#
root@router1:~# ping 192.168.20.1
PING 192.168.20.1 (192.168.20.1) 56(84) bytes of data.
64 bytes from 192.168.20.1: icmp_seq=1 ttl=64 time=0.384 ms
64 bytes from 192.168.20.1: icmp_seq=2 ttl=64 time=0.334 ms
^C
--- 192.168.20.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1009ms
rtt min/avg/max/mdev = 0.334/0.359/0.384/0.025 ms
root@router1:~# ping 192.168.30.1
PING 192.168.30.1 (192.168.30.1) 56(84) bytes of data.
64 bytes from 192.168.30.1: icmp_seq=1 ttl=64 time=0.716 ms
64 bytes from 192.168.30.1: icmp_seq=2 ttl=64 time=1.71 ms
^C
--- 192.168.30.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1025ms
rtt min/avg/max/mdev = 0.716/1.211/1.706/0.495 ms
root@router1:~# vtysh

Hello, this is FRRouting (version 10.7.1).
Copyright 1996-2005 Kunihiro Ishiguro, et al.

router1# show ip route ospf
Codes: K - kernel route, C - connected, L - local, S - static,
       R - RIP, O - OSPF, I - IS-IS, B - BGP, E - EIGRP, N - NHRP,
       T - Table, v - VNC, V - VNC-Direct, A - Babel, F - PBR,
       f - OpenFabric, t - Table-Direct,
       > - selected route, * - FIB route, q - queued, r - rejected, b - backup
       t - trapped, o - offload failure

IPv4 unicast VRF default:
O>* 10.0.11.0/30 [110/200] via 10.0.10.2, enp0s8, weight 1, 00:04:48
  *                        via 10.0.12.2, enp0s9, weight 1, 00:04:48
O>* 192.168.20.0/24 [110/200] via 10.0.10.2, enp0s8, weight 1, 00:06:37
O>* 192.168.30.0/24 [110/200] via 10.0.12.2, enp0s9, weight 1, 00:04:48
router1#
router1# traceroute 192.168.30.1
traceroute to 192.168.30.1 (192.168.30.1), 30 hops max, 60 byte packets
 1  192.168.30.1 (192.168.30.1)  1.215 ms  1.170 ms  1.156 ms
router1#
router1# ifconfig enp0s9 down
% Unknown command: ifconfig enp0s9 down
router1# exit
root@router1:~#
root@router1:~# ifconfig enp0s9 down
root@router1:~#
root@router1:~# ip a | grep enp0s9
4: enp0s9: <BROADCAST,MULTICAST> mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
root@router1:~#
root@router1:~# traceroute 192.168.30.1
traceroute to 192.168.30.1 (192.168.30.1), 30 hops max, 60 byte packets
 1  10.0.10.2 (10.0.10.2)  0.511 ms  0.798 ms  0.785 ms
 2  192.168.30.1 (192.168.30.1)  1.861 ms  1.800 ms  1.892 ms
root@router1:~#
root@router1:~# vtysh

Hello, this is FRRouting (version 10.7.1).
Copyright 1996-2005 Kunihiro Ishiguro, et al.

router1# show ip route ospf
Codes: K - kernel route, C - connected, L - local, S - static,
       R - RIP, O - OSPF, I - IS-IS, B - BGP, E - EIGRP, N - NHRP,
       T - Table, v - VNC, V - VNC-Direct, A - Babel, F - PBR,
       f - OpenFabric, t - Table-Direct,
       > - selected route, * - FIB route, q - queued, r - rejected, b - backup
       t - trapped, o - offload failure

IPv4 unicast VRF default:
O>* 10.0.11.0/30 [110/200] via 10.0.10.2, enp0s8, weight 1, 00:01:19
                           via 10.0.12.2, enp0s9 inactive, weight 1, 00:01:19
O>* 10.0.12.0/30 [110/300] via 10.0.10.2, enp0s8, weight 1, 00:00:52
O>* 192.168.20.0/24 [110/200] via 10.0.10.2, enp0s8, weight 1, 00:11:47
O>* 192.168.30.0/24 [110/300] via 10.0.10.2, enp0s8, weight 1, 00:01:19
router1#
router1# exit
root@router1:~# ifconfig enp0s9 up
root@router1:~#
root@router1:~#
root@router1:~#
root@router1:~# vtysh

Hello, this is FRRouting (version 10.7.1).
Copyright 1996-2005 Kunihiro Ishiguro, et al.

router1# conf t
router1(config)# int enp0s8
% Configuration applied with notes:
No changes found to be committed!
router1(config-if)# ip ospf cost 1000
router1(config-if)# exit
router1(config)# exit
router1# show ip route ospf
Codes: K - kernel route, C - connected, L - local, S - static,
       R - RIP, O - OSPF, I - IS-IS, B - BGP, E - EIGRP, N - NHRP,
       T - Table, v - VNC, V - VNC-Direct, A - Babel, F - PBR,
       f - OpenFabric, t - Table-Direct,
       > - selected route, * - FIB route, q - queued, r - rejected, b - backup
       t - trapped, o - offload failure

IPv4 unicast VRF default:
O   10.0.10.0/30 [110/300] via 10.0.12.2, enp0s9, weight 1, 00:00:17
O>* 10.0.11.0/30 [110/200] via 10.0.12.2, enp0s9, weight 1, 00:00:17
O>* 192.168.20.0/24 [110/300] via 10.0.12.2, enp0s9, weight 1, 00:00:17
O>* 192.168.30.0/24 [110/200] via 10.0.12.2, enp0s9, weight 1, 00:21:01
router1# exit
root@router1:~# sysctl net.ipv4.conf.all.rp_filter
net.ipv4.conf.all.rp_filter = 0
root@router1:~#
root@router1:~#
root@router1:~# ping -I 192.168.10.1 192.168.20.1
PING 192.168.20.1 (192.168.20.1) from 192.168.10.1 : 56(84) bytes of data.
64 bytes from 192.168.20.1: icmp_seq=9 ttl=64 time=0.477 ms
64 bytes from 192.168.20.1: icmp_seq=28 ttl=64 time=0.461 ms
64 bytes from 192.168.20.1: icmp_seq=29 ttl=64 time=0.513 ms
64 bytes from 192.168.20.1: icmp_seq=30 ttl=64 time=0.459 ms
64 bytes from 192.168.20.1: icmp_seq=31 ttl=64 time=0.467 ms
64 bytes from 192.168.20.1: icmp_seq=32 ttl=64 time=0.488 ms
64 bytes from 192.168.20.1: icmp_seq=33 ttl=64 time=0.459 ms
64 bytes from 192.168.20.1: icmp_seq=34 ttl=64 time=0.506 ms
64 bytes from 192.168.20.1: icmp_seq=35 ttl=64 time=0.514 ms
64 bytes from 192.168.20.1: icmp_seq=36 ttl=64 time=0.732 ms
^C
--- 192.168.20.1 ping statistics ---
36 packets transmitted, 36 received, 0% packet loss, time 35606ms
rtt min/avg/max/mdev = 0.423/0.744/2.279/0.493 ms
root@router1:~# ping -I 192.168.10.1 192.168.20.1
PING 192.168.20.1 (192.168.20.1) from 192.168.10.1 : 56(84) bytes of data.
64 bytes from 192.168.20.1: icmp_seq=1 ttl=63 time=0.625 ms
64 bytes from 192.168.20.1: icmp_seq=2 ttl=63 time=0.616 ms
64 bytes from 192.168.20.1: icmp_seq=3 ttl=63 time=0.528 ms
64 bytes from 192.168.20.1: icmp_seq=4 ttl=63 time=0.485 ms
64 bytes from 192.168.20.1: icmp_seq=5 ttl=63 time=0.582 ms
64 bytes from 192.168.20.1: icmp_seq=6 ttl=63 time=0.518 ms
64 bytes from 192.168.20.1: icmp_seq=7 ttl=63 time=0.680 ms
64 bytes from 192.168.20.1: icmp_seq=8 ttl=63 time=0.788 ms
^C
--- 192.168.20.1 ping statistics ---
19 packets transmitted, 19 received, 0% packet loss, time 18425ms
rtt min/avg/max/mdev = 0.485/0.556/0.788/0.072 ms
root@router1:~#
```

# router2

# router3
