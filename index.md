---
layout: default
title: Module 1
---

## HQ-RTR
```bash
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
 ip ospf authentication message-digest-key 1 md5 P@ssw0rd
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
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 P@ssw0rd

interface isp
 ip address 172.16.2.2/28
 ip nat outside

interface tunnel.0
 ip address 10.10.10.2/30
 ip tunnel 172.16.2.2 172.16.1.2 mode gre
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
Coming Soon
```

## BR-CLI
```bash
Coming Soon
```

## BR-FW
```bash
Coming Soon
```

## HQ-SW
```bash
Coming Soon
```

## HQ-CLI
```bash
Coming Soon
```

## HQ-SRV
```bash
Coming Soon
```

## BR-SRV
```bash
Coming Soon
```
