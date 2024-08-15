# Rapport de Configuration : Installation et Configuration d'un Serveur ESXi et de VMs avec Routage
Auteurs : Cédric De Dryver
Date de Rédaction : 11/08/2024

### 1. Installation et Configuration Initiale d'ESXi
Premièrement, il faut se procurer une image ISO de notre hyperviseur ESXi 7 sous VMWare, disponible via ce lien ([download vmware esxi 7](https://archive.org/details/vmware-esxi-7)). Après le téléchargement, nous allons l'installer sur VMWare. Il faut conserver la majorité des configurations de base, sauf au niveau du réseau, où il faut le configurer en mode bridge afin d'avoir accès à l'interface ESXi depuis notre PC local. Il faut egalement prévoir assez de memoire a notre hyperviseur car nous allons installer 3 VM dessus, prévoir + de 20go de stockage pour notre datacenter. Lors de l'initialisation, il nous sera demandé de définir un mot de passe à conserver pour se connecter à l'interface. Après l'initialisation, l'hyperviseur nous fournira une adresse IP qui nous permettra d'accéder à l'interface d'administration de l'hyperviseur

### 2. Création et Configuration des Machines Virtuelles (VMs)
Nous allons installer 3  virtual machines CentOS 7 sur notre hyperviseur. Pour faire cela, depuis l'interface ESXi, il faut aller dans la categorie "Machines Virtuelles" et Créer / Enregistrer une machine virtuelle [![image-2024-08-15-113500529.png](https://i.postimg.cc/SNW9jX0S/image-2024-08-15-113500529.png)](https://postimg.cc/nChrPhcg)
Ensuite un menu s'ouvre pour nous demander le type de création, nous allons choisir l'option "Déployer une machine virtuelle a partir d'un fichier OVF
ou OVA". Il va nous demander de déposer 2 fichier, un vdmk & un ovf / ova. J'ai cherché et j'ai trouvé un lien de telechargement pour avoir ces fichier pour CentOS a cette url : [linuxvmimages.com/images/centos-7/](https://www.linuxvmimages.com/images/centos-7/).
Ensuite nous pouvons continuer l'installation avec les parametres par defaut. Il faut reproduire cela 3 fois & nommer correctement nos machines virtuelles (CentOS1 - Client / Webserver / Router etc..)

### 3. Création des VLANs

Nous allons nous rendre dans le menu "Mise en réseau" et ajouter 2 nouveau groupe de ports. [![image-2024-08-15-114407370.png](https://i.postimg.cc/y8mTqQ6T/image-2024-08-15-114407370.png)](https://postimg.cc/FYKS3xLf)
Ici nous allons créer un VLAN10 & un VLAN20 avec chacun un id different (10 & 20 disons).
Ensuite nous allons eteindre nos VM et modifier leurs parametres réseaux. Pour se faire, il faut aller sur l'interface d'administration ESXi d'une Virtual Machine (1) , ouvrir le menu "Actions" (2) et "Modifier les paramètres" (3): [![image-2024-08-15-114740891.png](https://i.postimg.cc/WbjGGmwF/image-2024-08-15-114740891.png)](https://postimg.cc/jCgnK79t)


VM1 (Client) : Affectée au VLAN 10 avec l'interface ens33.
VM2 (Serveur Web) : Affectée au VLAN 20 avec l'interface ens34.
VM3 (Routeur) : Servant de routeur entre les VLANs avec plusieurs interfaces (pour chaque VLAN).
3. Configuration du Routage entre VLANs
La VM routeur a été configurée pour permettre la communication entre les différents VLANs. Des règles iptables ont été mises en place pour permettre le routage et la NAT (Network Address Translation) afin que les VMs puissent accéder à Internet.

NAT et Masquerading : La commande suivante a été utilisée pour masquer les adresses IP internes :
bash
Copier le code
sudo iptables -t nat -A POSTROUTING -o ens36 -j MASQUERADE
Des tests de connectivité ont été effectués avec succès pour assurer le bon fonctionnement du routage.

4. Dépannage et Résolution des Problèmes
Lors de la configuration, plusieurs problèmes ont été rencontrés, notamment :

Problème de Résolution DNS : Le client ne pouvait pas résoudre les noms de domaine. Ce problème a été résolu en configurant correctement le fichier /etc/resolv.conf sur la VM client et en vérifiant que le routeur ne bloquait pas les requêtes DNS (port 53).

Blocage de Paquets par iptables : Les règles iptables initiales bloquaient le trafic ICMP et UDP. Des règles spécifiques ont été ajoutées pour autoriser le trafic sur les interfaces concernées, ce qui a résolu le problème.

5. Analyse des Commandes Utilisées
Chaque commande utilisée a été expliquée en détail pour garantir une compréhension claire :

Commandes iptables : Les règles ont été soigneusement documentées pour permettre la gestion du trafic entre les VLANs et pour autoriser le trafic sortant vers Internet.

Diagnostic avec traceroute : L'installation de traceroute a été nécessaire pour diagnostiquer les problèmes de réseau. L'outil a permis d'identifier les routeurs qui ne répondaient pas aux requêtes ICMP, ce qui a été résolu en ajustant les règles iptables.

6. Conclusion et Recommandations
La procédure suivie a permis de configurer un environnement réseau fonctionnel avec routage entre VLANs et accès à Internet pour les VMs. Toutefois, il est recommandé d'effectuer les configurations de pare-feu avec précaution, en testant chaque règle pour éviter des blocages inattendus. Les utilisateurs devraient également s'assurer que les configurations DNS sont correctement appliquées pour éviter les problèmes de résolution de noms de domaine.

Références :

Documentation officielle ESXi
Tutoriels sur iptables et la gestion des VLANs sous Linux
