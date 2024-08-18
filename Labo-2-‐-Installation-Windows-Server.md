# Rapport de Configuration : Configuration d'un ESXI & installation d'un Windows Server
Auteur : Cédric De Dryver  
Date de Rédaction : 11/08/2024

## 1. Prise en main de l’ESXi
### 1.1 Accès à l’ESXi
**Connexion à l'hyperviseur :**

Ouvrez un navigateur web et connectez-vous à l'hyperviseur via l'URL fournie dans l'énoncé ([https://hyp-01.lssystem.be/](https://hyp-01.lssystem.be/)). Utilisez vos identifiants de laboratoire pour vous connecter.

**Repérage de la VM ESXi :**

Une fois connecté à l'interface Proxmox, localisez la VM ESXi correspondant à l'identifiant de votre groupe (4[GG]1, où [GG] est votre identifiant de groupe). Dans notre cas, nous prendrons la VM 4101.

**Changement de la configuration :**

Connectez-vous à la VM ESXi via la console fournie dans Proxmox. Pour changer l'adresse IP, ouvrez les paramètres de l'ESXi depuis la console en pressant la touche F2. Connectez-vous à la machine virtuelle avec les identifiants par défaut : login="root" et password="Test1234!".

Une fois authentifié, changez immédiatement le mot de passe pour des raisons de sécurité. Ensuite, accédez au menu de modification des paramètres réseau pour passer en mode IP statique, ce qui signifie que l'IP ne changera pas, contrairement au mode DHCP qui attribue dynamiquement une IP.

**Voici la configuration à effectuer :**

[![Configuration réseaux](https://i.postimg.cc/3wt7M7bh/image-2024-08-16-225425544.png)](https://postimg.cc/p953zNHc)

### 1.2 Modification du nom d'hôte et de l'IQN
**Activation du service SSH :**

Dans l'interface ESXi, sous Manage -> Services, démarrez le service SSH (TSH SSH) pour permettre les connexions SSH, si ce n'est pas déjà fait par défaut.

**Modification du nom d'hôte (hostname) :**

Établissez une connexion SSH avec votre hôte ESXi en utilisant un client SSH (comme PuTTY ou la commande ssh sous Linux/Mac). Dans notre cas, nous utilisons Linux, donc ouvrez un terminal et entrez la commande suivante :

`ssh root@172.31.201.10`

Il vous sera demandé un mot de passe, identique à celui que vous avez modifié précédemment.

Une fois connecté, exécutez la commande suivante pour changer le nom d'hôte :

`esxcli system hostname set --host=<nom_hote>`

Remplacez <nom_hote> par le nouveau nom que vous souhaitez attribuer à votre ESXi. Dans notre cas, le nom a été modifié en "3tl1-2".

**Modification de l'IQN :**

Pour configurer l'IQN (iSCSI Qualified Name), exécutez la commande suivante :

**esxcli iscsi adapter set -A vmhba64 -n iqn.1998-01.com.vmware:<nom_hote>:1013172761:64**

Remplacez <nom_hote> par le nom d'hôte que vous avez défini précédemment.  
Si le système ne reconnaît pas cet adaptateur, il est probablement nécessaire de l'installer. Vous pouvez le faire depuis l'interface ESXi en naviguant vers Storage -> Adapters -> Software iSCSI pour créer votre adaptateur iSCSI logiciel.

**Désactivation du service SSH :**

Pour des raisons de sécurité, une fois les modifications terminées, retournez dans l'interface ESXi et arrêtez le service SSH.

## 2. Configuration Réseau de l’ESXi
### 2.1 Configuration du Port Group
**Accès à la configuration réseau :**

Dans l'interface ESXi, accédez à la section Networking et cherchez le Port Group VMs.

**Changement de l'ID VLAN :**

Modifiez l'ID du VLAN du Port Group VMs pour qu'il corresponde à celui attribué à votre groupe. Dans notre cas, nous avons modifié le VM Network pour y attribuer l'ID VLAN 210.

Remarque : Un problème a été rencontré ici, où il était mentionné que les IDs seraient par défaut 250, mais tous les VLAN IDs étaient configurés à 0.

**Configuration du VMkernel NIC :**

Allez dans l'onglet VMkernel NICs et configurez l'interface VMKernel attachée au Port Group SAN avec l'adresse IP correspondant à l’ESX1 SAN IP (10.0.1.10).

Remarque : Un autre problème a été rencontré ici, car je n'ai pas trouvé de Port Group SAN, donc j'ai utilisé VM Network à la place.

### 2.2 Configuration du stockage distant
**Accès à l'adaptateur iSCSI :**

Dans l'onglet Storage, allez dans la section Adaptateurs.

**Configuration de l'authentification CHAP :**

Configurez l'adaptateur iSCSI pour utiliser l'authentification CHAP. Le login sera l'ID de votre groupe (ici 10), et le mot de passe sera superIscsiSecret.

**Configuration du Discovery dynamique :**

Modifiez la découverte dynamique (Dynamic Discovery) de l'adaptateur pour qu'il pointe vers l'IP du TrueNAS, qui est l'IP .1 du sous-réseau de votre ESXi SAN IP.

Remarque : Il n'y avait pas de "Dynamic Discovery" disponible, mais un "Dynamic Target" qui semble remplir la même fonction. En temps normal, il faut configurer l'adaptateur réseau que nous souhaitons utiliser pour nos VM, sur lequel nous avons configuré l'IP statique 10.0.1.1 comme indiqué ici :

[![image-2024-08-18-110055998.png](https://i.postimg.cc/XY8PFz4D/image-2024-08-18-110055998.png)](https://postimg.cc/tssDGD1h)

Cependant, je n'arrive pas à accéder au réseau 10.0.1.0. ESXi indique que le réseau n'est pas accessible, même si mes configurations IP semblent correctes. Je ne sais pas ce qui bloque ici, donc je ne peux pas avancer sur le reste de ce laboratoire. La partie suivante reste théorique et n'a pas pu être appliquée en pratique.

Voici un aperçu des logs quand j'essaye de découvrir le réseau 10.0.1.1:

`2024-08-18T09:03:47.433Z: [iscsiCorrelator] 43531883us: [vob.iscsi.discovery.connect.error] discovery failure on vmhba64 to 10.0.1.1 because of a network connection failure.`

`2024-08-18T09:03:47.433Z: [iscsiCorrelator] 43532357us: [esx.problem.storage.iscsi.discovery.connect.error] iSCSI discovery to 10.0.1.1 on vmhba64 failed. The iSCSI Initiator could not establish a network connection to the discovery address`

**Création d’un nouveau datastore :**

Une fois le SAN configuré, créez un nouveau datastore sur l'espace de stockage du TrueNAS. Ce datastore servira à stocker les fichiers de configuration et de disque des machines virtuelles.

Accédez au menu Datastore, et créez un nouveau datastore en choisissant l'option "Mount NFS Datastore" et en fournissant les informations de votre TrueNAS pour s'y connecter.

## 3. Installation d'un Serveur Windows
**Création de la VM :**
Dans l'interface ESXi, créez une nouvelle machine virtuelle en lui attribuant les ressources suivantes : 2 cœurs CPU, 2 Go de RAM, 50 Go de disque dur.

**Installation de Windows Server :**

Lors de la création de la VM, sélectionnez l'ISO de Windows Server à partir du datastore ISO (fichier SERVER_EVAL_x64FRE_en-us.iso). Choisissez la version Standard avec l’option Desktop Experience.

**Configuration de base :**

Une fois Windows installé, effectuez les configurations suivantes :

Installez les VMWare Tools pour améliorer l'intégration.
* Changez le nom de la machine en suivant une convention de nommage cohérente.
* Configurez le fuseau horaire correctement.
* Attribuez une IP statique à la VM dans le sous-réseau de vos VMs.
* Configuration des rôles et services :

Configurez les rôles suivants sur votre serveur :

* Active Directory Domain Service
* DNS
* DHCP
* File Sharing
* Promotion en tant que Domain Controller :

Promouvez votre serveur en tant que contrôleur de domaine en choisissant un nom de domaine dans le TLD .lab.

**Vérification de l'installation :**

Utilisez les commandes dcdiag et dcdiag /test:DNS pour vérifier que la configuration est correcte.

### 4. Installation des autres VMs
**Installation d'une VM Windows (poste client) :**
Répétez les étapes précédentes pour installer une autre VM sous Windows qui servira de poste client.

**Installation d'une VM Linux (pour le monitoring) :**
Installez une VM sous Linux qui servira ultérieurement pour le monitoring des services.

## 5. Questions et Concepts Clés
**Organisational Unit (OU) :**
Une OU est une unité organisationnelle dans Active Directory qui sert à regrouper des utilisateurs, des groupes, des ordinateurs ou d'autres OUs pour faciliter la gestion. Les OU permettent de déléguer des droits d'administration spécifiques à différentes sections d'une organisation.

**GPO (Group Policy Object) :**
Un GPO est un objet de stratégie de groupe qui permet de gérer les configurations et les permissions des utilisateurs et des ordinateurs dans un domaine Active Directory. Les GPO sont utilisés pour définir les paramètres de sécurité, installer des logiciels à distance, et configurer des environnements de travail utilisateur de manière centralisée.

**Security Group vs Distribution Group :**
Un Security Group est utilisé pour attribuer des permissions à des ressources (fichiers, dossiers, imprimantes) tandis qu'un Distribution Group est utilisé pour créer des listes de distribution email, permettant de gérer l'envoi d'emails à un groupe spécifique de personnesCreation de l'adaptateur iscsi
