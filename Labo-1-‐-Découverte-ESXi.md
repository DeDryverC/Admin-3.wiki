### Rapport de Configuration : Installation et Configuration d'un Serveur ESXi et de VMs avec Routage
Auteur : Cédric De Dryver
Date de Rédaction : 11/08/2024

### 1. Installation et Configuration Initiale d'ESXi
La première étape consiste à se procurer une image ISO de l'hyperviseur ESXi 7 de VMware, disponible via ce lien : [Télécharger VMware ESXi 7](https://archive.org/details/vmware-esxi-7). Une fois le téléchargement terminé, vous pouvez procéder à l'installation sur VMware. Il est recommandé de conserver la majorité des configurations par défaut, sauf pour la configuration réseau, où il est nécessaire de passer en mode bridge afin d'accéder à l'interface ESXi depuis votre PC local.

Il est également crucial de prévoir suffisamment de mémoire pour l'hyperviseur, car trois machines virtuelles seront installées. Un espace de stockage supérieur à 20 Go doit être réservé pour le datacenter. Lors de l'initialisation, il vous sera demandé de définir un mot de passe, à conserver pour les futures connexions à l'interface. Après l'initialisation, l'hyperviseur fournira une adresse IP permettant d'accéder à l'interface d'administration.

### 2. Création et Configuration des Machines Virtuelles (VMs)
Nous allons installer trois machines virtuelles CentOS 7 sur l'hyperviseur ESXi. Pour ce faire, accédez à l'interface ESXi, puis dans la catégorie "Machines Virtuelles", sélectionnez "Créer / Enregistrer une machine virtuelle".
[![image-2024-08-15-113500529.png](https://i.postimg.cc/SNW9jX0S/image-2024-08-15-113500529.png)](https://postimg.cc/nChrPhcg)


Choisissez l'option "Déployer une machine virtuelle à partir d'un fichier OVF ou OVA". Vous devrez fournir deux fichiers : un fichier VMDK et un fichier OVF/OVA. Vous pouvez télécharger ces fichiers pour CentOS à partir du lien suivant : [CentOS VM Images](https://www.linuxvmimages.com/images/centos-7/).

Continuez l'installation en utilisant les paramètres par défaut. Répétez cette procédure trois fois et nommez les machines virtuelles de manière appropriée (CentOS1 - Client, CentOS2 - Webserver, CentOS3 - Router).

Installation des Packages Nécessaires
NB : Si vous rencontrez des erreurs lors de l'installation des packages, référez-vous à la section Troubleshooting (#5.1) pour résoudre le problème.

VM Client : Installez les outils réseau curl, wget, et net-tools, qui vous permettront d'afficher des pages web via une URL. Commande à exécuter :
`sudo yum install -y curl wget net-tools`
VM Webserver : Installez le serveur web Apache httpd. Commandes à exécuter :
`sudo yum install -y httpd`
`sudo systemctl start httpd`
`sudo systemctl enable httpd`
`echo "Hello, World! Administration des réseaux 3 - Cédric De Dryver" | sudo tee /var/www/html/index.html`
Autorisez ensuite le trafic HTTP sur le pare-feu :
`sudo firewall-cmd --permanent --add-service=http`
`sudo firewall-cmd --reload`
### 3. Création des VLANs
Accédez au menu "Mise en réseau" dans l'interface ESXi, puis ajoutez deux nouveaux groupes de ports.

[![image-2024-08-15-114407370.png](https://i.postimg.cc/y8mTqQ6T/image-2024-08-15-114407370.png)](https://postimg.cc/FYKS3xLf)

Créez un VLAN10 et un VLAN20, chacun avec un ID distinct (10 et 20 respectivement). Ensuite, éteignez les machines virtuelles et modifiez leurs paramètres réseau. Pour cela, accédez à l'interface d'administration ESXi d'une machine virtuelle, ouvrez le menu "Actions", puis sélectionnez "Modifier les paramètres".

[![image-2024-08-15-114740891.png](https://i.postimg.cc/WbjGGmwF/image-2024-08-15-114740891.png)](https://postimg.cc/jCgnK79t)

Dans l'interface de configuration, modifiez l'adaptateur réseau pour associer le VLAN10 à la VM "Client". Répétez cette opération pour la VM "Webserver", en associant cette fois le VLAN20.

Pour la troisième VM "Router", ajoutez un adaptateur réseau supplémentaire afin d'avoir une interface dans le VLAN10 et une autre dans le VLAN20. Vous pouvez également ajouter un troisième adaptateur pour connecter la VM au réseau par défaut de l'hyperviseur ESXi, afin de lui permettre d'accéder à Internet.

4. Configuration du Routage entre VLAN:
Premièrement, il faut configurer le routage IP sur notre Routeur, afin de permettre le traffic entre nos 2 VLANs:
Il faut verifier que le fichier **/etc/sysctl.conf **a le routage ip actif, au niveau de la ligne **net.ipv4.ip_forward**, elle doit etre égale a un, si pas, il faut modifier (`sudo vi /etc/syctl.conf` et mettre `net.ipv4.ip_forward = 1` et appliquer les modifs avec `sudo sysctl -p`)

Ensuite il faut configurer notre VLAN10 sur notre routeur:
Première etape, voir nos connexions réseau géré par NetworkManager: `nmcli connection show` ce qui devrait nous envoyer ceci:
[![image-2024-08-15-122038917.png](https://i.postimg.cc/SNSJDg29/image-2024-08-15-122038917.png)](https://postimg.cc/pySWdYBV)

Il faut identifier quelle device correspond a quel VLAN, ici ens33 est le VLAN10 et le ens35 le VLAN20 (le ens36 est notre adaptateur par defaut de notre hyperviseur). Pour identifier en detail nous pouvons utiliser cette commande `ip addr show`.

Nous allons maintenant configurer les interface pour VLAN10 & VLAN20:

`sudo nmcli con mod <interfaceX_name> ipv4.addresses <IP_ADDRESS_VLANX>/<SUBNET_MASK>`
`sudo nmcli con mod <interfaceX_name> ipv4.method manual`
`sudo nmcli con up <interfaceX_name>`

Pour la VLAN 10, interfaceX_name sera ens33,l'IP_ADDRESS_VLANX sera 192.168.10.1 et le SUBNET_MASK = 24
Ensuite nous mettons le mode manuel pour l'addressage, et nous relançons notre network via la commande `con up`.

Pour la VLAN20, l'interface sera ens35, adresse ip 192.168.20.1 et nous gardons le meme mask.

Ensuite sur nos 2 autre VMs, nous allons modifier la passerelle par defaut, pour pointer vers l'adresse IP du routeur correspondant à leur VLAN, en executant ces commandes : 
`sudo nmcli con mod <interface_name> ipv4.gateway <ip_address_gateway`
`sudo nmcli con up <interface_name>`

Pour notre VM Client qui est sur le VLAN10, l'interface sera normalement ens33 et l'ip_address_gateway = 192.168.10.1
Pour notre VM Webserveur sur le VLAN20, l'interface devrait etre la meme, et l'ip_address_gateway = 192.168.20.1

Routage et NAT : La VM "Router" doit être configurée pour permettre le routage entre les VLANs. Pour cela, des règles iptables sont nécessaires.

NAT (Masquerading) : Ajoutez une règle iptables pour masquer les adresses IP internes :

`sudo iptables -t nat -A POSTROUTING -o ens36 -j MASQUERADE`

Autorisation du Trafic entre VLANs : Assurez-vous que le routage entre les VLANs est correctement configuré. Vous pouvez vérifier la connectivité en pingant les adresses IP des différentes VMs.

A cette étape, j'ai rencontré un probleme (je pouvais ping l'addresse de ma VM Webserveur depuis mon client, mais le curl ne fonctionnait pas). Les details du probleme et la solution se trouvent dans la partie "Troubleshooting" #5.2.

Test de Connectivité : Vérifiez que la VM "Client" peut accéder au serveur web hébergé sur la VM "Webserver" en utilisant la commande curl.

5. Troubleshooting et Résolution des Problèmes
5.0. Outils pratique pour débugger les problèmes:
Nous pouvons ajouter des règles iptables pour journaliser le trafic transféré:
`sudo iptables -A FORWARD -j LOG --log-prefix "FORWARD drop: " --log-level 4`
Pour voir ces logs lors que nous effectuons des commande type ping / curls, il faut voir ce fichier via la commande tail:
`sudo tail -f /var/log/messages`
- Verifier les règles iptables via cette commande : `sudo iptables-save`
- Verifier les tables de routage: `ip route show`
- Verifier les configurations de l'interface réseau: `ip addr show`
- Tester la connectivité avec traceroute: `sudo yum install traceroute -y`
`traceroute 8.8.8.8`




5.1. Problème avec yum


5.2. Blocage des Paquets par iptables
Résolution de Problèmes de Connectivité : Si les paquets ICMP ou UDP sont bloqués, ajoutez les règles suivantes :

`sudo iptables -A OUTPUT -p udp --dport 53 -j ACCEPT`
`sudo iptables -A INPUT -p udp --sport 53 -j ACCEPT`
`sudo iptables -A OUTPUT -p icmp -j ACCEPT`
`sudo iptables -A INPUT -p icmp -j ACCEPT`

Si certaines règles iptables bloquent le trafic, vous pouvez les ajuster ou les supprimer. Par exemple, pour autoriser tout le trafic dans les chaînes FWDI_public, FWDO_public, et IN_public, utilisez les commandes suivantes :

`sudo iptables -I FWDI_public 1 -j ACCEPT`
`sudo iptables -I FWDO_public 1 -j ACCEPT`
`sudo iptables -I IN_public 1 -j ACCEPT`


Conclusion
La configuration a permis de mettre en place un environnement réseau fonctionnel avec routage entre VLANs et accès à Internet pour les VMs. Les erreurs potentielles ont été identifiées et résolues, permettant ainsi une connectivité complète. Pour garantir une maintenance efficace, il est recommandé de documenter les règles iptables et de vérifier régulièrement les paramètres DNS.