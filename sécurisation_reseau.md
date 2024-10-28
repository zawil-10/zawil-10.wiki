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

### Affichez et analysez les tables arp de IT-01, RED-01 et de RT-01.  
arp -a

# Sur RED-01
arp -a

# Sur RT-01 (selon le type de routeur, la commande peut différer)
show ip arp

### 3) Dans un fonctionnement standard, quel trafic peut être intercepté par un terminal ?   

Dans un réseau normal, un terminal ne peut intercepter que le trafic qui lui est destiné, ou le trafic de diffusion (broadcast) dans le réseau local. Cependant, avec des techniques de type "man-in-the-middle" (MITM) comme l'empoisonnement ARP, un terminal peut tromper d'autres machines pour intercepter le trafic non destiné.

### 4) Activez l’IPv4 forwarding sur IT-01.   
L'activation du forwarding IPv4 sur IT-01 permet au trafic de passer par IT-01 vers une autre destination. Voici la commande pour l’activer sur un système Linux :
echo 1 > /proc/sys/net/ipv4/ip_forward

### 5) Utilisez arpspoof sur RED-01 pour intercepter le trafic entre IT-01 et RT-01.   
Sur RED-01, exécutez arpspoof pour empoisonner la table ARP de IT-01 et du routeur RT-01 afin qu'ils croient tous deux que RED-01 est la passerelle.

# Empoisonnement ARP pour tromper IT-01 (en faisant croire que RED-01 est RT-01)
arpspoof -i eth0 -t 10.1.0.1 10.1.0.254

# Empoisonnement ARP pour tromper RT-01 (en faisant croire que RED-01 est IT-01)
arpspoof -i eth0 -t 10.1.0.254 10.1.0.1

6) Comparez les deux types d’empoisonnement.
Dans l'empoisonnement ARP unidirectionnel, un seul des deux appareils (IT-01 ou RT-01) est trompé, ce qui signifie que seul le trafic d'un sens est intercepté. Dans l'empoisonnement bidirectionnel (ou double empoisonnement), les deux appareils sont trompés, permettant à RED-01 d'intercepter tout le trafic entre IT-01 et RT-01.   

### 7) Quelles sont les limitations de cette technique ?   
Les limitations de l'empoisonnement ARP incluent :

Détection : Des systèmes de détection d'intrusion (IDS) et des outils de surveillance réseau peuvent détecter l'empoisonnement ARP.
Confinement au sous-réseau local : L'empoisonnement ARP fonctionne uniquement dans le même sous-réseau.
Nécessité d'un accès au réseau local : Un attaquant doit être sur le même réseau local pour effectuer cette attaque.   
### 8) Quel type d'attaque est réalisé ici ?   
Il s'agit d'une attaque de type "Man-in-the-Middle" (MITM) via empoisonnement ARP. L'attaquant intercepte et peut potentiellement modifier le trafic entre deux appareils.

### 9) Comment se protéger ?   
Voici des mesures pour se protéger contre l'empoisonnement ARP :

Utiliser des tables ARP statiques : Configurer des entrées ARP statiques sur des machines critiques, bien que cela puisse être difficile à maintenir dans de grands réseaux.
Activer la protection ARP dynamique : Certains équipements réseau supportent la "Dynamic ARP Inspection" (DAI) pour vérifier les correspondances IP/MAC.
Utiliser HTTPS/TLS : Même si l'attaque intercepte le trafic, le chiffrement rend la manipulation ou la lecture des données plus difficile.
Utiliser des VPN : Un VPN chiffre le trafic et le protège contre les interceptions locales.
Systèmes de détection d'intrusion : Les IDS peuvent alerter l'administrateur réseau des anomalies liées à des attaques ARP.


