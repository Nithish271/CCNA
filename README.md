# CCNA
Notes


day 2:
same type of device - cross over
PC/Router to SW - straight-through

day 4:

en
conf t
hostname R1

enable password CCNA (for unencrypted pass)
service password-encryption (to encrypt the above)
enable secret CCNA (more ecure pass)

day 6:

show mac address-table
ipconfig /release

day 8:

do show ip interface brief

en
conf t
int g0/0
ip add x.x.x.x 255.255.255.255
no shut

do show running-config
write

day 9:

speed 1000 (for gigabit eth interface)
duplex full

E - 10
F - 10/100
G - 100/1000

day 11:

ip route x.x.x.x 255.255.255.0 g.g.g.g

day 16:

int g0/0
sw mode access
sw mode trunk

sw access vlan 10
sw trunk allowed vlan 10,20 (need to create a vlan if it is not connected directly)

sh int trunk (to view trunk int details)

ROAS

int g0/0
no shut

int g0/0.10
encapsulation dot1q 10
ip add x.x.x.x 255.255.255.0

no int g0/0 (to remove a int) 

L3 sw4

default int g1/0/2
int g1/0/2
no sw

ip routing (to enable routing)

int vlan 10
ip add x.x.x.x 255.255.255.252

DTP

sh int g0/1 sw (to look into details)
sw nonegotiate (to disable auto negotiation)

do sh vtp status

vtp domain CCNA
vlan 10
vlan 20

vtp mode transparent
vtp mode client

vtp password cisco

STP:

- **10 Mbps:** 100
- **100 Mbps:** 19
- **1000 Mbps (1 Gbps):** 4
- **10 Gbps:** 2

en
sh spanning-tree vlan 1
sh spanning-tree detail

conf t
spanning-tree vlan 1 root primary
spanning-tree vlan 2 root secondary

int f0/2
spanning-tree vlan 1 cost 100
spanning-tree port priority 240

int f0/3
spanning-tree portfast
spanning-tree bpdugaurd enable

RSTP

int range f0/1-2 
spanning-tree link-type point-to-point
spanning-tree portfast

EtherChannel
L2
int range f0/1-2
channel-group 1 mode ?
int po1
switchport mode trunk

show etherchannel summary

L3
int range f0/1-2
no switchport
channel-group 1 mode ?
int po1
switchport mode trunk
ip add x.x.x.x
ip routing

show etherchannel load-balance
port-channel load-balance

ip add x.x.x.x d.d.d.d 111 (111 is ad)


EIGRP

int l0 (loopback interface)

router eigrp 100
network 0.0.0.0 255.255.255.255 (wildcard mask) used to enable eigrp on all networks
do show ip protocols
passive-interface g0/0
no auto-summary (to disable auto summary)
show ip eigrp neighbors
show ip route eigrp
show ip eigrp topology

OSPF 

broadcast ip 224.0.0.5

router ospf 1 (process id)
network x.x.x.x 0.0.0.0(wildcard mask) area 0

default-information originate (to make a router advertise default route)
ip route 0.0.0.0 0.0.0.0 x.x.x.x
show ip ospf database
show ip ospf neighbor
show ip ospf interface

int range g0/0-1
ip ospf 1 area 0
router ospf 1
passive-interface l0
passive-interface default (enables passive on all int)
auto-cost reference-bandwidth

do show controllers s0/0/0 (to check DCE or DTE in serial interfaces)
no ip ospf network point-to-point
no ip ospf dead-interval
no ip ospf hello-interval

HSRP active standby
multicast IPv4 v1: 224.0.0.2
				v2: 224.0.0.102
VMAC v1: 0000.0c07.acXX (XX = HSRP group)
		v2: 0000.0c9f.fXXX (XXX = HSRP group)

VRRP master backup
VMAC: 0000.5e00.01XX (XX = VRRP group)

GLBP: only this can LB between same subnet
AVG is elected
upto 4 AVFs are assigned by the AVG
VMAC: 0007.b400.XXYY (XX = GLBP group, YY = AVF number)

HSRP config

int g0/0
standby version 2
standby 1 ip x.x.x.x (1=group)
standby 1 priority 200
standby preempt

IPv6

int g0/0
ipv6 add x.x.x.x.x.x
show ipv6 int brief

ipv6 unicast-routing

ipv6 add 2001:db8::/64 eui-64 (to configure eui64 ipv6 add) (2001:db8:: is the network prefix)
ipv6 enable
FE80::eui64 (link local address)

ipv6 enable


R2(config)#ip access-list standard 1
R2(config-std-nacl)#permit 172.16.1.0 0.0.0.255
R2(config-std-nacl)#deny any
R2(config-std-nacl)#int g0/0
R2(config-if)#ip access-group 1 out

The standard ACL number range is 1-99 and **1300-1999
The extended ACL number range is 100-199 and 2000-2699

R1(config)#ip access-list extended 100

R1(config-ext-nacl)#do show ip access-list

Extended IP access list 100

10 deny ip 172.16.2.0 0.0.0.255 host 172.16.1.1 (50 match(es))

20 permit ip any any (6 match(es))

Extended IP access list 101

10 deny udp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq domain

20 permit ip any any


R1(config-ext-nacl)#15 deny tcp 172.16.2.0 0.0.0.255 host 192.168.1.0 eq 443

R1(config-ext-nacl)#16 deny tcp 172.16.2.0 0.0.0.255 host 192.168.1.0 eq 80

R1(config-ext-nacl)#exit


R1(config)#do show ip access-list

Extended IP access list 100

10 deny ip 172.16.2.0 0.0.0.255 host 172.16.1.1 (50 match(es))

15 deny tcp 172.16.2.0 0.0.0.255 host 192.168.1.0 eq 443

16 deny tcp 172.16.2.0 0.0.0.255 host 192.168.1.0 eq www

20 permit ip any any (6 match(es))

Extended IP access list 101

10 deny udp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq domain

20 permit ip any any

CDP multicast MAC: 0100.0CCC.CCCC, 60secs, 180secs
LLDP multicast MAC: 0180.C200.000E 30secs, 120secs

show cdp neighbor
show cdp interface
no cdp enable
