# Configuration réseau

**IT-01** (PC utilisateur) :  
Interface : eth0  
Adresse IP : 10.1.0.1/24  
Passerelle : 10.1.0.254 (RT-01)

## matiere examen 

![image](https://github.com/user-attachments/assets/eabad37a-0f47-4df0-90e8-b84e6cd902dd)


Commandes pour configurer IT-01 (Linux) :
```bash
sudo ifconfig eth0 10.1.0.1 netmask 255.255.255.0
sudo route add default gw 10.1.0.254 eth0

sudo ifconfig eth0 10.1.0.100 netmask 255.255.255.0
sudo route add default gw 10.1.0.254 eth0

enable
configure terminal

! Configuration des ports en mode access (si VLAN 10 utilisé)
interface GigabitEthernet0/1
switchport mode access
switchport access vlan 10
no shutdown
exit

interface GigabitEthernet0/2
switchport mode access
switchport access vlan 10
no shutdown
exit

interface GigabitEthernet3/3
no shutdown
exit

enable
configure terminal

! Interface interne (réseau local)
interface GigabitEthernet3/3
ip address 10.1.0.254 255.255.255.0
no shutdown
exit

! Interface externe (vers Internet sur F0/1)
interface FastEthernet0/1
ip address dhcp
no shutdown
exit

! Configuration du NAT pour l'accès à Internet
access-list 1 permit 10.1.0.0 0.0.0.255
ip nat inside source list 1 interface FastEthernet0/1 overload

! Configuration des interfaces NAT
interface GigabitEthernet3/3
ip nat inside
exit

interface FastEthernet0/1
ip nat outside
exit

! Route par défaut pour Internet
ip route 0.0.0.0 0.0.0.0 FastEthernet0/1

exit
write memory

### Vérifier la configuration du NAT

show running-config | include ip nat
show running-config | include ip nat
ip nat inside source list 1 interface FastEthernet0/1 overload
show ip nat translations   

pour creer une route par default une fois que le dhcp est configurer 
ip route 0.0.0.0 0.0.0.0 dhcp   

Affichez et analysez les tables arp de IT-01, RED-01 et de RT-01.
´´´arp -n´´´


