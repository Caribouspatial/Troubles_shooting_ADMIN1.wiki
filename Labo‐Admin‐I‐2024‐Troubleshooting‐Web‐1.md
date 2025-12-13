## Labo-Admin-I-2024-Troubleshooting-Web-1
- Auteur(s) : Aerts Justin
- Date : 13/12/2025
- Usage des IAG : [oui](https://claude.ai/share/b07a0fa7-e861-4821-b6bc-61b31dc7a366) (lien vers la discussion avec Claude.ai)

## 1. Bug Report

Situation du client :
Le serveur de www gère deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab. L'adresse blog.woodytoys.lab affiche www.woodytoys.lab au lieu du blog.

Le réseau en question est simulé dans GNS3, voici une image du réseau : 

<img width="815" height="662" alt="image" src="https://github.com/user-attachments/assets/4bc27c52-a3c5-40c1-ad56-a097da2c32f1" />

Pour recréer le bug, il faut activer le service dhcpd sur le serveur dhcp dans le répertoire etc/dhcp, et le service named sur resolver et soa dans le répertoire etc/bind. Il faut aussi activer Apache sur le serveur.
Pour cela je n'ai pas pris de risque et ai exécuté :
- bash repair-config.sh
- apache2ctl restart

Je vérifie avec la commande ps -A et netstat -nltpu que le service apache2 est bien activé :
<img width="1024" height="481" alt="image" src="https://github.com/user-attachments/assets/53d73ef3-a1c9-4b90-858a-6e4c6fc49a27" />

Pour constater le problème, il faut taper depuis un terminal directeur ou atelier les commandes suivantes :
- links http://www.woodytoys.lab/index.html
- links http://blog.woodytoys.lab/index.html

On constate que les deux commandes renvoient bien vers la même page.
<img width="807" height="132" alt="image" src="https://github.com/user-attachments/assets/a50be2cb-bd5b-4f30-9b88-e8351fd5553b" />

## 2. Collecte des symptômes

Depuis un des terminaux, faisons un nslookup pour voir si le site blog.woodytoys.lab a bien la même adresse que le serveur web, étant donné que la commande links de reproduction du problème n'a pas généré d'erreur, l'IP doit être celle du serveur www, et c'est le cas : voir image ci-dessous.

<img width="822" height="228" alt="image" src="https://github.com/user-attachments/assets/9c2c000a-2c7f-4662-b7d9-525287ae5e89" />

De retour sur le serveur web, on vérifie que le service apache2 écoute bien sur le port 80 (http) :

<img width="1026" height="138" alt="image" src="https://github.com/user-attachments/assets/c99fdca5-46d2-4343-b8bb-094e69d090f0" />
apache2 écoute bien sur le port http.

Je place une capture Wireshark entre le switch et le serveur www et tape sur un des terminaux les commandes links citées plus haut.
Les deux premiers paquets sont pour le site www.woodytoys.lab et les deux derniers pour le blog.

<img width="905" height="130" alt="image" src="https://github.com/user-attachments/assets/e962fecc-58ff-4415-ab42-58d969c7e946" />

En allant voir les Get host des deux discussions, on constate que les host correspondent bien à la demande de chaque discussion.

<img width="452" height="60" alt="image" src="https://github.com/user-attachments/assets/8d94b9d0-976f-45a7-8dab-b3b61fb67516" />
<img width="576" height="56" alt="image" src="https://github.com/user-attachments/assets/7f19c52d-51b8-417b-8e65-4e364e1b0dd6" />

On peut donc définitivement exclure que le problème vient du DNS.
L'ensemble des logs sont dans /var/log/apache2/www/access.log, tous les autres sont vides.

<img width="1518" height="236" alt="image" src="https://github.com/user-attachments/assets/e175be50-17da-4e02-ba34-1159d51a27be" />

J'utilise la commande apache2ctl -S, qui va m'afficher les paramètres des VirtualHost, les deux sites devront être sur le port 80.

<img width="963" height="371" alt="image" src="https://github.com/user-attachments/assets/b664043c-287f-4f3f-bd5e-99480d0ad84f" />

On trouve une erreur, le site blog n'est pas assigné au bon port (8000 au lieu de 80).

## 3. Identification et description du problème

- En résumé, les terminaux reçoivent la même page en appelant un site différent, les sites blog et www existent tous les deux et aucun message d'erreur ne s'affiche en appelant le site blog. Apache écoute bien sur le port 80, mais il n'y a que le site www qui est disponible sur ce port.

- Mon hypothèse est que comme blog.woodytoys.lab est sur le port 8000, il n'est jamais sollicité par le protocole http qui est sur le port 80, ce qui explique les logs vides de blog tant en access.log qu'en error.log.

Vérifions la config de blog.woodytoys.lab dans le répertoire etc/apache2/sites-enabled.

<img width="1107" height="384" alt="image" src="https://github.com/user-attachments/assets/a887784e-f861-49e4-b44f-3525044f8cb6" />

Le VirtualHost n'est pas sur le bon port, il faut le changer de 8000 à 80.

## 4. Proposition de solution

Modifier VirtualHost de *:8000 à *:80 dans blog-woodytoys-lab.conf.
Par précaution recharger le service apache2 avec apache2ctl restart, pour être sûr qu'il prend en compte la modification.

## Validation

Essayons un links http://blog.woodytoys.lab/index.html pour voir si le changement est correct.
<img width="687" height="136" alt="image" src="https://github.com/user-attachments/assets/4f047311-e5cc-4c8f-9b17-f602ce6d3d48" />
<img width="807" height="159" alt="image" src="https://github.com/user-attachments/assets/2406ca84-0830-4039-b630-0712ca79feb4" />

Comme on peut le voir, le site affiché est bien Blog et pas WWW. Problème résolu.

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/8b708c9a-9359-42c4-9713-399e5b3590d3" />
:) 

