Creation de l'adaptateur iscsi
Pas de vlan id 0 -> VM Network mis a id:210
hostname ?
Config TrueNAS : Impossible de se connecter au TrueNAS 10.0.1.1 : 

## 1. Prise en main de l’ESXi
### 1.1 Accès à l’ESXi
Connexion à l'hyperviseur :

Ouvrez un navigateur web et connectez-vous à l'hyperviseur via l'URL fournie dans l'énoncé (https://hyp-01.lssystem.be).
Utilisez vos identifiants de laboratoire pour vous connecter.

**Repérage de la VM ESXi :**

Une fois connecté à l'interface Proxmox, localisez la VM ESXi correspondant à l'identifiant de votre groupe (4[GG]1, où [GG] est votre identifiant de groupe). Ici dans notre cas nous prendrons donc la 4101.

**Changement de la configurations :**

Connectez-vous à la VM ESXi via la console fournie dans Proxmox.
Pour changer l'adresse IP, nous allons modifier les réglages de notre ESXi, pour cela il faudra ouvrir les paramètres de ESXi depuis la console en pressant la touche F2, il faudra se connecter a la machine virtuelle avec les identifiant par défaut, c'est-a-dire login="root" et le password="Test1234!".
Dès que nous sommes authentifié, nous allons directement changer le mot de passe pour des questions de Sécurité. Ensuite nous irons dans le menu de modification des parametres réseau afin de passer en mode statique et non en mode DHCP qui attribuera une IP dynamiquement.
Pour cela nous allons faire cette configuration:

[![image-2024-08-16-225425544.png](https://i.postimg.cc/3wt7M7bh/image-2024-08-16-225425544.png)](https://postimg.cc/p953zNHc)

### 1.2 Modification du nom d'hôte et de l'IQN
**Activation du service SSH :**

Allez dans l'interface ESXi, sous Manage -> Services, et démarrez le service TSH SSH pour permettre les connexions SSH si il n'est pas actif par défaut ( (ce qui était mon cas).

**Modification du nom d'hôte (hostname) :**

Établissez une connexion SSH avec votre hôte ESXi en utilisant un client SSH (comme PuTTY ou la commande ssh sous Linux/Mac).

Dans notre cas nous utilisons linux et nous allons nous connecter en ouvrant un terminal & en insérant cette commande:

`ssh root@172.31.201.10`

Il nous demandera un mot de passe pour se connecter, ce sera le même que celui que nous avons modifié précedemment.

Dès que nous sommes connecté, il faudra exécuter la commande suivante pour changer le nom d'hôte :

`esxcli system hostname set --host=<nom_hote>`

Remplacez <nom_hote> par le nouveau nom que vous souhaitez attribuer à votre ESXi.
Dans notre cas, nous avons modifié le nom pour être "3tl1-2" 

**Modification de l'IQN :**

Pour configurer l'IQN (iSCSI Qualified Name), exécutez la commande suivante :

`esxcli iscsi adapter set -A vmhba64 -n iqn.1998-01.com.vmware:<nom_hote>:1013172761:64`

Remplacez <nom_hote> par le nom d'hôte que vous avez défini précédemment.
Si le systeme ne reconnait pas cet adaptateur, c'est qu'il va probablement falloir l'installer, c'est un soucis que j'ai rencontré. Nous allons aller dans l'interface ESXi, naviguer dans Storage-> Adapters -> Software iSCSI et créer notre iSCSI Software adapter.

Désactivation du service SSH :

Pour des raisons de sécurité, une fois les modifications terminées, retournez dans l'interface ESXi et stoppez le service SSH.  

## 2. Configuration Réseau de l’ESXi
### 2.1 Configuration du Port Group
Accès à la configuration réseau :

Dans l'interface ESXi, accédez à la section Networking et cherchez le Port Group VMs.

**Changement de l'ID VLAN :**

Modifiez l'ID du VLAN du Port Group VMs pour qu'il corresponde à celui attribué à votre groupe.
Dans notre cas, nous allons modifier le VM Network pour y mettre l'id VLAN 210.  
-> problème recontré ici, il nous avait été dis que les ids seraient par defaut 250, je n'ai vu que des VLAN IDs a 0.

**Configuration du VMkernel NIC :**

Allez dans l'onglet VMkernel NICs et configurez l'interface VMKernel attachée au Port Group SAN avec l'adresse IP correspondant à l’ESX1 SAN IP (10.0.1.10).  
-> problème rencontré ici, je n'ai pas trouvé de Port Group SAN, donc j'ai 

### 2.2 Configuration du stockage distant
**Accès à l'adaptateur iSCSI :**

Dans l'onglet Storage, allez dans la section Adaptateurs.
Configuration de l'authentification CHAP :

Configurez l'adaptateur iSCSI pour utiliser l'authentification CHAP. Le login sera l'ID de votre groupe (ici 10) et le mot de passe sera superIscsiSecret.
**Configuration du Discovery dynamique :**

Modifiez la découverte dynamique (dynamic discovery) de l'adaptateur pour qu'il pointe vers l'IP du TrueNAS, qui est l'IP .1 du subnet de votre ESXi SAN IP.

-> Problème bloquant ici, premièrement il n'y a pas de dynamic discovery mais un dynamic target, qui fait la même chose. En temps normal il faut donc mettre le Network Adapter que nous souhaitons utiliser pour nos VM et sur lequel nous avons configuré l'ip statique 10.0.1.1 comme ceci : 

Cependant, je n'arrive pas a accéder au réseau 10.0.1.0 visiblement, ESXi m'indique que le reseau est unreacheable meme si mes configurations ip m'ont l'air OK. Je ne sais pas ce qui bloque ici mais je ne sais pas avancer sur le reste de ce laboratoire. La partie qui suivera reste théorique et n'as pas pu être appliqué en réalité.

Création d’un nouveau datastore :

Une fois le SAN configuré, créez un nouveau datastore sur l'espace de stockage du TrueNAS. Ce datastore servira à stocker les fichiers de configuration et de disque des machines virtuelles.
3. Installation d'un Serveur Windows
Création de la VM :

Dans l'interface ESXi, créez une nouvelle machine virtuelle en lui attribuant les ressources suivantes : 2 cœurs CPU, 2 Go de RAM, 50 Go de disque dur.
Installation de Windows Server :

Lors de la création de la VM, sélectionnez l'ISO de Windows Server à partir du datastore ISO (fichier SERVER_EVAL_x64FRE_en-us.iso).
Choisissez la version Standard avec l’option Desktop Experience.
Configuration de base :

Une fois Windows installé, effectuez les configurations suivantes :
Installez les VMWare Tools pour améliorer l'intégration.
Changez le nom de la machine pour une convention de nommage cohérente.
Configurez le fuseau horaire correctement.
Attribuez une IP statique à la VM dans le subnet de vos VMs.
Configuration des rôles et services :

Configurez les rôles suivants sur votre serveur :
Active Directory Domain Service
DNS
DHCP
File Sharing
Promotion en tant que Domain Controller :

Promouvez votre serveur en tant que contrôleur de domaine en choisissant un nom de domaine dans le TLD .lab.
Vérification de l'installation :

Utilisez les commandes dcdiag et dcdiag /test:DNS pour vérifier que la configuration est correcte.
4. Installation des autres VMs
Installation d'une VM Windows (poste client) :

Répétez les étapes précédentes pour installer une autre VM sous Windows qui servira de poste client.
Installation d'une VM Linux (pour le monitoring) :

Installez une VM sous Linux qui servira ultérieurement pour le monitoring des services.
5. Questions et Concepts Clés
Organisational Unit (OU) :

Une OU est une unité organisationnelle dans Active Directory qui sert à regrouper des utilisateurs, des groupes, des ordinateurs ou d'autres OUs pour faciliter la gestion.
GPO (Group Policy Object) :

Un GPO est un objet de stratégie de groupe qui permet de gérer les configurations et les permissions des utilisateurs et des ordinateurs dans un domaine Active Directory.
Security Group vs Distribution Group :

Un Security Group est utilisé pour attribuer des permissions à des ressources tandis qu'un Distribution Group est utilisé pour créer des listes de distribution email. Les Security Groups peuvent avoir différents scopes comme Global, Universal, et Domain Local, chacun ayant des applications spécifiques en termes de portée et d'assignation de permissions.