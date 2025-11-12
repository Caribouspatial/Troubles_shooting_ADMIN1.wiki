## Mise en contexte
Le réseau se trouve dans une machine virtuelle Linux Ubuntu et est simulée dans le logiciel GNS3.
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

## Mon analyse : le serveur DHCP ne donne pas adresse de sortie de réseau ou d'IP et se renvoie lui même comme DNS.
## Correction :
1) corriger la configuration dhcpd
Version de départ : 
<img width="891" height="604" alt="image" src="https://github.com/user-attachments/assets/c2c89e0d-ca0a-4516-91e3-58341e8ebb32" />
Version corrigée :
<img width="867" height="603" alt="image" src="https://github.com/user-attachments/assets/bca14b18-1cab-4a35-9b48-06924a61f29f" />

2) Vérifier que les services fonctionnes : 
ici le service dhcpd n'était pas allumé, j'ai utilisé la commande: service isc-dhcp-server restart
<img width="960" height="782" alt="image" src="https://github.com/user-attachments/assets/e86d9df7-8286-4466-8cae-33487d7002d0" />

pinger le gateway :
<img width="1756" height="642" alt="image" src="https://github.com/user-attachments/assets/6596742c-a043-487f-9d62-3b52c929cbb1" />
pinger 8.8.8.8 :
<img width="1729" height="420" alt="image" src="https://github.com/user-attachments/assets/37dcabf7-6d1e-4fb3-b7c8-fdd9c2b0fd4a" />
pinger avec un nom : ici (ping google.com) ne fonctionne pas
<img width="851" height="420" alt="image" src="https://github.com/user-attachments/assets/437c8ba1-ba82-441b-b3b3-272a01616c8a" />

3) Vérifier le fonctionnement du résolveur
Dans la console du résolveur, faire #cd /etc/systemd, puis nano resolved.conf.
Voici la config de base:
<img width="824" height="580" alt="image" src="https://github.com/user-attachments/assets/6b12dd4d-ac2b-4e18-b8f4-1b913bb0bac9" />
Voici ma modification:
<img width="816" height="512" alt="image" src="https://github.com/user-attachments/assets/8a80aca5-8871-4cda-b1c7-53d604902e13" />
Le lien symbolique du dossier de config dns est vide et c'est visiblement le resolv.conf dans /etc et non pas celui dans /etc/systemd qui est utilisé.Je vais remplir avec les information dont j'ai besoin.

1) Réécrire à l'intérieure du fichier:
<img width="806" height="338" alt="image" src="https://github.com/user-attachments/assets/77c144f1-873a-4bfb-8e72-871028533faf" />
2) Pinger google.com
<img width="808" height="513" alt="image" src="https://github.com/user-attachments/assets/69e6e411-58b8-4da4-a7ba-7167dd984f89" />
## Résumé des modifications:
Le protocole dhcp fonctionne, les pc ont accès au routeur et à internet, mais uniquement avec des addresses ip.
La résolution dns ne fonctionne pas car le service "bind -g" n'a pas été activé. La modification faite ci-dessus ne fonctionne pas en dehors du résolveur.





 