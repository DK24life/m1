---
layout: default
title: Module 1
---

## HQ-RTR
```bash
admin:admin
en
conf t
hostname HQ-RTR
ip domain-name au-team.irpo
ip name-server 192.168.100.2
ntp timezone utc+3

username net_admin
 password P@ssw0rd
 role admin

interface vl100
 ip address 192.168.100.1/27
 ip nat inside

interface vl200
 ip address 192.168.200.1/24
 ip nat inside
 dhcp-server 1

interface vl999
 ip address 192.168.99.1/29
 ip nat inside

interface isp
 ip address 172.16.1.2/28
 ip nat outside

interface tunnel.0
 ip address 10.10.10.1/30
 ip tunnel 172.16.1.2 172.16.2.2 mode gre
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit

port ge0
 service-instance ge0/isp
  encapsulation untagged
  connect ip interface isp
  exit

port ge1
 service-instance ge1/vl100
  encapsulation dot1q 100 exact
  rewrite pop 1
  connect ip interface vl100
  exit
 service-instance ge1/vl200
  encapsulation dot1q 200 exact
  rewrite pop 1
  connect ip interface vl200
  exit
 service-instance ge1/vl999
  encapsulation dot1q 999 exact
  rewrite pop 1
  connect ip interface vl999
  exit
 exit

ip route 0.0.0.0/0 172.16.1.1

router ospf 1
 ospf router-id 10.10.10.1
 passive-interface default
 no passive-interface tunnel.0
 network 10.10.10.0/30 area 0
 network 192.168.100.0/27 area 0
 network 192.168.200.0/24 area 0
 network 192.168.99.0/29 area 0
 exit

ip nat pool VLAN100 192.168.100.1-192.168.100.30
ip nat pool VLAN200 192.168.200.1-192.168.200.254
ip nat pool VLAN999 192.168.99.1-192.168.99.6
ip nat source dynamic inside-to-outside pool VLAN100 overload interface isp
ip nat source dynamic inside-to-outside pool VLAN200 overload interface isp
ip nat source dynamic inside-to-outside pool VLAN999 overload interface isp

ip pool VLAN200 192.168.200.2-192.168.200.254
dhcp-server 1
 pool VLAN200 1
  mask 24
  gateway 192.168.200.1
  dns 192.168.100.2
  domain-name au-team.irpo
  exit
 exit

write memory
```

## BR-RTR
```bash
admin:admin
en
conf t
hostname BR-RTR
ip domain-name au-team.irpo
ip name-server 192.168.100.2
ntp timezone utc+3

username net_admin
 password P@ssw0rd
 role admin

interface int1
 ip address 10.20.10.1/30
 ip nat inside
 
interface isp
 ip address 172.16.2.2/28
 ip nat outside

interface tunnel.0
 ip address 10.10.10.2/30
 ip tunnel 172.16.2.2 172.16.1.2 mode gre
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit

port ge0
 service-instance ge0/isp
  encapsulation untagged
  connect ip interface isp
  exit

port ge1
 service-instance ge1/int1
  encapsulation untagged
  connect ip interface int1
  exit
 exit

ip route 0.0.0.0/0 172.16.2.1

router ospf 1
 ospf router-id 10.10.10.2
 passive-interface default
 no passive-interface tunnel.0
 no passive-interface int1
 network 10.20.10.0/30 area 0
 network 10.10.10.0/30 area 0
 exit

ip nat pool BR-Net 10.0.0.1-10.254.254.254
ip nat source dynamic inside-to-outside pool BR-Net overload interface isp

write memory
```

## ISP
```bash
root:toor
hostnamectl set-hostname ISP.au-team.irpo
timedatectl set-timezone Europe/Moscow

mkdir -p /etc/net/ifaces/ens4 /etc/net/ifaces/ens5
cp /etc/net/ifaces/ens3/options /etc/net/ifaces/ens4/
cp /etc/net/ifaces/ens3/options /etc/net/ifaces/ens5/
sed -i 's/BOOTPROTO=static/BOOTPROTO=dhcp/g' /etc/net/ifaces/ens3/options
echo "172.16.1.1/28" > /etc/net/ifaces/ens4/ipv4address
echo "172.16.2.1/28" > /etc/net/ifaces/ens5/ipv4address

sed -i 's/net.ipv4.ip_forward = 0/net.ipv4.ip_forward = 1/g' /etc/net/sysctl.conf

apt-get update && apt-get install -y iptables
iptables -t nat -A POSTROUTING -s 172.16.1.0/28 -o ens3 -j MASQUERADE
iptables -t nat -A POSTROUTING -s 172.16.2.0/28 -o ens3 -j MASQUERADE
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables.service

reboot
```

## BR-CLI
```bash
user:resu > terminal$ su-
hostnamectl set-hostname BR-CLI.au-team.irpo
timedatectl set-timezone Europe/Moscow

mkdir -p /etc/net/ifaces/ens3
sed 's/BOOTPROTO=dhcp/BOOTPROTO=static/gi' /etc/net/ifaces/ens18/options > /etc/net/ifaces/ens3/options
echo "10.20.30.2/30" > /etc/net/ifaces/ens3/ipv4address
echo "default via 10.20.30.1" > /etc/net/ifaces/ens3/ipv4route
printf "search au-team.irpo\nnameserver 192.168.100.2\n" > /etc/net/ifaces/ens3/resolv.conf

reboot
```

## BR-FW (через BR-CLI)
```bash
browser > 10.20.30.1:8443
Admin:IdecoP@ssw0rd
Управление сервером > Терминал 
hostnamectl set-hostname BR-FW.au-team.irpo
Маршрутизация > OSPF
MD5, Key ID = 1, Пароль = P@ssw0rd > Сохранить
Локальные интерфейсы > Добавить (OSPF turn ON)
oif0, 0, Normal, 1 > Добавить
```

## HQ-SW
```bash
hostnamectl set-hostname HQ-SW.au-team.irpo
timedatectl set-timezone Europe/Moscow

apt-get update && apt-get install -y openvswitch
systemctl enable --now openvswitch

for iface in ens3 ens4 ens5; do
    mkdir -p /etc/net/ifaces/$iface
    printf "TYPE=eth\nBOOTPROTO=manual\nONBOOT=yes\n" > /etc/net/ifaces/$iface/options
done
systemctl restart network

ovs-vsctl add-br SW
ovs-vsctl add-port SW ens3 trunk=100,200,999
ovs-vsctl add-port SW ens4 tag=100
ovs-vsctl add-port SW ens5 tag=200
systemctl restart ovs-vswitchd.service

ovs-vsctl show
```

## HQ-CLI
```bash
hostnamectl set-hostname HQ-CLI.au-team.irpo
timedatectl set-timezone Europe/Moscow

mkdir -p /etc/net/ifaces/ens3
sed 's/BOOTPROTO=static/BOOTPROTO=dhcp/gi' /etc/net/ifaces/ens18/options > /etc/net/ifaces/ens3/options

systemctl restart network
```

## HQ-SRV
```bash
Coming Soon
```

## BR-SRV
```bash
Coming Soon
```
