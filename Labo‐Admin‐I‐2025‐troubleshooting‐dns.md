## Troubleshooting DNS Situation 1
- Auteur(s) : Aerts Justin
- Date : 23/11/2025
- Usage des IAG : [oui](https://claude.ai/share/57b7edf3-e777-4b8e-97b6-0885a99f6a19)

## 1. Bug Report
- aucune indication sur le problème n'est donnée. 

Voici une représentation du réseau où se trouve le problème:
<img width="822" height="654" alt="image" src="https://github.com/user-attachments/assets/c0ba6933-7a9e-469e-a264-3dcf3296fe8c" />

Afin de trouver les bugs dans cette simulation, il faut:
- Allumer l'ensemble des machines de la simulation.
- Démarrer les services "dhcpd -d" de "dhcp" et "named -g" de "resolver" dans leur répertoire respectif soit /etc/dhcp/ et  /etc/bind/.
- Depuis le terminal du poste "direction" faire un ping de www.google.com.

Résultat du ping: "ping: www.google.com : Temporary failure in name resolution"

## 2. Collecte des symptômes
- "Temporary failure in name resolution" veut dire que le service DNS ne répond pas
- Depuis le terminal du poste "direction" faire un ping 8.8.8.8 (hôte distant) pour vérifier que "dhcp" fonctionne correctement: 
    - Résultat attendu : Les paquets des pings doivent être transmis
    - Résultat obtenu : Les paquets des pings sont transmis correctement
Image du résultat:

<img width="717" height="243" alt="image" src="https://github.com/user-attachments/assets/b51834b9-6561-4eb3-81af-e2a8deeca557" />

- Placer une capture Wireshark sur la connexion entre le switch et le "resolver" et faire un ping www.google.com depuis "direction":
<img width="1340" height="429" alt="image" src="https://github.com/user-attachments/assets/6e7e41b3-68ae-4e96-8bf0-e29b96a5188e" />

192.168.0.11 est l'IP de "direction" et 192.168.0.2 est l'IP de "resolver". On observe que "direction" envoie une demande DNS IPV4 (type A) et IPV6 (type AAAA) à "resolver", mais que les demandes sont refusée par le serveur. Par la même occasion, "dhcp" donne bien la bonne adresse de serveur DNS.


## 3. Identification et description du problème
Il semble que le service DNS soit mal configuré voir pas configuré du tout. Le serveur "resolver" reçoit les demande DNS mais ne les traites pas.

## 4. Proposition de solution
- Vérifier la configuration "etc/bind/named.conf" de "resolver"
- Config "resolver" avant modification: 
<img width="524" height="646" alt="image" src="https://github.com/user-attachments/assets/cf51a068-4890-40c7-89d8-ad8307f7c97e" />

- Observations:
    - le réseaux local pour les demandes récursives n'est pas le bon, le bon réseaux est: 192.168.0.0/24
    - la config renvoi bien vers le serveur "soa" pour les requêtes sur "woodytoys.lab" : 192.168.0.3
    - la config du serveur "soa" nest pas à modifier, mais pour pinger www.woodytoys.lab il faut activer le service "named"

- À modifier:
    - le réseaux local de réponse des demandes récursives (192.168.0.0/24)
    - activer le service de "soa"

- Config "resolver" après modification : 
<img width="478" height="635" alt="image" src="https://github.com/user-attachments/assets/201bf83e-9b9f-4af2-86ff-bf19b03d0b4c" />


## Validation

Pour vérifier que le changement résous le problème, relancer le service "named -g" et depuis le terminal "direction", faire un ping www.google.com.
- Résultat attendu : un retour de ping positif
- Résultat obtenu : voir image ci-dessous

<img width="660" height="298" alt="image" src="https://github.com/user-attachments/assets/56039844-2d9e-4d38-a42c-3aced083399b" />
- Le ping à réussi !
- Pour être sûr vérifions dans le terminal "atelier":
<img width="808" height="335" alt="image" src="https://github.com/user-attachments/assets/c9879d12-cbe9-4504-b314-a68ad48ac908" />

- En démmarant le service "named" du serveur "soa" on peut pinger www.woodytoys.lab.
<img width="812" height="283" alt="image" src="https://github.com/user-attachments/assets/9128aa2f-2043-4989-99b4-7da09f779273" />



