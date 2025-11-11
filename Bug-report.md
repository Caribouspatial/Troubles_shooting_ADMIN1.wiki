## Mise en contexte

Dans les consignes données, il est demandé d'activer dans le serveur _résolveur _ le service "bind -g" dans le répertoire /etc/named/. Le répertoire named n'existe pas dans ma version.
  


## Taches effectués:
- activé le service "dhcpd -d" dans le répertoire /etc/dhcp/ comme demandé.

-dans les pc client, j'ai effectué les commandes suivantes :
root@direction:/# ping 192.168.0.254
ping: connect: Network is unreachable

root@direction:/# ping 8.8.8.8
ping: connect: Network is unreachable

root@atelier:/# cat /etc/resolv.conf
search woodytoys.lab
nameserver 192.168.0.1      **//le serveur DHCP se donne lui-même come DNS, l'adresse devrait être 192.168.0.2**

root@atelier:/# ip addr show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo    
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host          **//aucune adresse n'est assignée**
       valid_lft forever preferred_lft forever
76: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether e6:e3:ac:6d:fd:3a brd ff:ff:ff:ff:ff:ff

Mon analyse : le serveur DHCP ne donne pas adresse de sortie de réseau ou d'IP étant donné que le serveur DHCP et résolveur sont interchangé.
<img width="891" height="604" alt="image" src="https://github.com/user-attachments/assets/c2c89e0d-ca0a-4516-91e3-58341e8ebb32" />

 