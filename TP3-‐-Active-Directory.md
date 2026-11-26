
# TP3 — Active Directory avec Windows Server 2025

## Préparation du stockage Proxmox

Nous avons commencé par préparer l'espace de stockage nécessaire à l'installation de Windows Server 2025.

Pour ce laboratoire, nous devons disposer d'un stockage capable d'accueillir les images ISO de Windows Server et des pilotes VirtIO.

Depuis le Jump Server, nous nous sommes connectés à l'interface web de Proxmox sur `hyps0201`.

Nous avons ensuite vérifié les stockages existants dans :

`Datacenter > Storage`

Les stockages `iscsi-san02` et `lvm-san02`, configurés lors du TP2, étaient toujours disponibles.

### Suppression de l'ancien stockage ZFS

Sur `hyps0201`, nous avons vérifié le pool ZFS présent dans :

`hyps0201 > Disks > ZFS`

Le pool nommé `ZFS` utilisait deux disques locaux :

- `/dev/vdb` : environ 17 Gio
- `/dev/vdc` : environ 17 Gio

Nous avons supprimé l'ancien pool ZFS afin de libérer l'espace nécessaire au nouveau stockage.

Nous avons ensuite nettoyé les disques concernés depuis :

`hyps0201 > Disks > Wipe Disk`

Nous avons vérifié que les opérations se terminaient correctement.

Le disque `/dev/vda`, contenant le système Proxmox, n'a pas été modifié.

**\* screen \***

### Création du stockage Directory

Après avoir libéré les disques, nous avons créé un nouveau stockage de type Directory.

Dans :

`hyps0201 > Disks > Directory > Create Directory`

Nous avons créé un stockage nommé `iso-g02`, destiné à accueillir les images ISO.

Nous avons ensuite vérifié sa présence dans :

`Datacenter > Storage`

Le type de contenu `ISO image` a été activé pour permettre le stockage des images d'installation.

**\* screen \***

## Téléchargement des images ISO

Nous avons ensuite ajouté les images ISO nécessaires à l'installation des machines Windows.

Dans :

`hyps0201 > iso-g02 > ISO Images`

Nous avons ajouté l'image de Windows Server 2025, enregistrée sous le nom `isoWin.iso`.

Nous avons également ajouté l'image contenant les pilotes VirtIO, enregistrée sous le nom `virtio.iso`.

Les pilotes VirtIO sont disponibles à l'adresse suivante :

`https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso`

Les deux images sont désormais disponibles dans le stockage `iso-g02` :

| Fichier | Taille approximative |
|---|---|
| isoWin.iso | 5,60 Gio |
| virtio.iso | 837 Mio |

Les pilotes VirtIO sont nécessaires pour permettre à Windows de reconnaître certains périphériques virtuels, notamment le contrôleur SCSI et la carte réseau.

**\* screen \***

## Création de la première machine virtuelle Windows Server

Nous avons ensuite créé une première machine virtuelle sur `hyps0201`.

Cette machine servira de contrôleur de domaine Active Directory.

Dans Proxmox, nous avons utilisé l'option `Create VM`.

Nous avons configuré la machine avec les paramètres suivants :

| Paramètre | Valeur |
|---|---|
| VM ID | 102 |
| Nom | DC-G02 |
| Hyperviseur | hyps0201 |
| Système | Windows Server 2025 |
| Image ISO | isoWin.iso |
| BIOS | OVMF (UEFI) |
| Machine | q35 |
| Contrôleur SCSI | VirtIO SCSI single |
| Processeur | 2 cœurs |
| Mémoire | 4096 Mio |
| Disque | 40 Gio |
| Stockage | lvm-san02 |
| TPM | Version 2.0 |

Nous avons sélectionné le stockage partagé `lvm-san02` pour le disque virtuel de Windows.

Le stockage `iso-g02` est utilisé pour conserver les images ISO.

La taille du disque a été limitée à 40 Gio afin de respecter la consigne du laboratoire imposant un maximum de 50 Go par machine Windows.

Nous avons également configuré un BIOS UEFI et ajouté un module TPM 2.0.

**\* screen \***

### Configuration réseau de la VM

Dans l'onglet `Network`, nous avons configuré l'interface réseau de la machine virtuelle.

Les paramètres utilisés sont les suivants :

| Paramètre | Valeur |
|---|---|
| Bridge | vmnets |
| Modèle | VirtIO (paravirtualized) |
| VLAN Tag | 20 |
| Firewall | Activé |

Le bridge `vmnets` avait été configuré lors du TP2 pour connecter les machines virtuelles aux réseaux étudiants.

Nous avons utilisé le VLAN 20, associé au réseau :

`10.2.0.0/24`

La passerelle de ce réseau est `10.2.0.1`, configurée sur pfSense.

**\* screen \***

## Installation de Windows Server 2025

Après avoir créé la VM `DC-G02`, nous l'avons démarrée depuis l'interface Proxmox.

Nous avons ouvert l'onglet `Console` pour accéder à l'assistant d'installation de Windows Server.

Au démarrage, la machine affichait le message :

`Press any key to boot from CD or DVD...`

Nous avons démarré sur l'image ISO Windows afin de lancer l'installation.

### Sélection de la version de Windows

Dans l'assistant d'installation, nous avons choisi les paramètres suivants :

- Langue : English (United States)
- Format régional : French (Belgium)
- Installation : Windows Server

Nous avons ensuite sélectionné l'édition :

`Windows Server 2025 Standard Evaluation (Desktop Experience)`

Cette édition dispose d'une interface graphique permettant d'administrer les différents services Windows depuis Server Manager.

Nous avons accepté les conditions de licence puis poursuivi l'installation.

**\* screen \***

### Problème de détection du disque virtuel

Lors de la sélection du disque d'installation, Windows ne détectait aucun disque disponible.

Le disque de 40 Gio était pourtant bien présent dans les paramètres matériels de la VM.

Ce problème provenait de l'utilisation du contrôleur `VirtIO SCSI`, dont le pilote n'est pas intégré nativement à l'installateur Windows.

Nous avons donc dû charger manuellement le pilote correspondant.

**\* screen \***

### Ajout des pilotes VirtIO

Dans Proxmox, nous avons ajouté un second lecteur CD/DVD contenant l'image `virtio.iso`.

La machine virtuelle disposait alors de deux lecteurs :

- Un lecteur contenant l'image de Windows Server 2025.
- Un lecteur contenant les pilotes VirtIO.

Nous avons rencontré un problème lors de cette étape : le lecteur contenant les pilotes apparaissait temporairement comme `undefined` ou `unmounted`.

Dans l'assistant Windows, seul le lecteur contenant l'image Windows était initialement visible.

Après avoir vérifié les lecteurs CD/DVD et redémarré la machine virtuelle, les deux images ISO ont été correctement détectées.

Le lecteur VirtIO était alors visible sous :

`CD Drive (D:) virtio-win-0.1.302`

**\* screen \***

### Chargement du pilote VirtIO SCSI

Dans l'assistant d'installation Windows, nous avons sélectionné :

`Load Driver > Browse`

Nous avons ensuite ouvert le lecteur contenant les pilotes VirtIO et parcouru les dossiers suivants :

`vioscsi > 2k25 > amd64`

Nous avons sélectionné le pilote :

`Red Hat VirtIO SCSI controller`

Après son chargement, Windows a pu détecter le disque virtuel de 40 Gio.

Nous avons sélectionné l'espace non alloué sur ce disque pour lancer l'installation de Windows Server 2025.

**\* screen \***

### Installation du système

Une fois le disque détecté, nous avons lancé l'installation de Windows Server 2025.

L'assistant a procédé à la copie des fichiers, à l'installation des composants Windows et à la préparation du système.

La machine virtuelle a ensuite redémarré automatiquement afin de terminer l'installation.

**\* screen \***

### Configuration du compte administrateur

À la fin de l'installation, Windows nous a demandé de définir le mot de passe du compte local `Administrator`.

Nous avons renseigné le mot de passe et confirmé la configuration.

Une fois sur l'écran de verrouillage, nous avons utilisé la combinaison `Ctrl + Alt + Delete` depuis la console Proxmox pour accéder à l'écran de connexion.

Nous nous sommes ensuite connectés avec le compte `Administrator`.

Après l'ouverture de session, Windows a automatiquement lancé Server Manager.

L'installation de Windows Server 2025 est désormais terminée.

**\* screen \***

## Configuration de Windows Server

Avant d'installer les différents rôles nécessaires à Active Directory, nous avons configuré les paramètres de base du serveur.

### Modification du nom du serveur

Depuis Server Manager, nous avons accédé à :

`Server Manager > Local Server > Computer name`

Nous avons ensuite ouvert les propriétés système et utilisé l'option `Change` pour modifier le nom de la machine.

Le nom choisi est :

`DC-G02`

Ce nom permet d'identifier le futur contrôleur de domaine de notre groupe.

Nous avons conservé temporairement la machine dans le groupe de travail `WORKGROUP`, puisque le domaine Active Directory n'a pas encore été créé.

Nous avons ensuite redémarré le serveur pour appliquer la modification.

Après le redémarrage, nous avons vérifié que le nouveau nom apparaissait correctement dans Server Manager.

**\* screen \***

### Configuration du fuseau horaire

Le fuseau horaire configuré par défaut après l'installation correspondait à celui de la côte ouest des États-Unis :

`(UTC-08:00) Pacific Time (US & Canada)`

Depuis :

`Server Manager > Local Server > Time zone`

Nous avons utilisé l'option `Change time zone` pour sélectionner le fuseau horaire correspondant à la Belgique :

`(UTC+01:00) Brussels, Copenhagen, Madrid, Paris`

Nous avons également conservé l'ajustement automatique de l'heure d'été.

Cette configuration est importante pour Active Directory, notamment pour l'authentification Kerberos, qui nécessite une synchronisation correcte de l'heure entre les machines du domaine.

**\* screen \***

### Installation du pilote réseau VirtIO

Avant de configurer l'adresse IP du serveur, nous avons vérifié les interfaces réseau disponibles.

Depuis la barre de recherche Windows, nous avons exécuté :

`ncpa.cpl`

Cette commande permet d'accéder directement à la fenêtre `Network Connections`.

Cependant, aucune interface réseau n'était affichée.

Comme pour le contrôleur SCSI lors de l'installation de Windows, le pilote de la carte réseau VirtIO n'était pas installé.

Nous avons donc ouvert l'explorateur de fichiers et accédé au lecteur CD/DVD contenant l'image `virtio.iso`.

Nous avons parcouru les dossiers suivants :

`NetKVM > 2k25 > amd64`

Dans ce dossier, nous avons effectué un clic droit sur le fichier :

`netkvm.inf`

Nous avons ensuite sélectionné l'option `Install` afin d'installer le pilote réseau.

Après l'installation, nous avons de nouveau ouvert les connexions réseau avec `ncpa.cpl`.

Une interface Ethernet était désormais disponible avec le pilote suivant :

`Red Hat VirtIO Ethernet Adapter`

La carte réseau virtuelle est donc correctement reconnue par Windows Server.

**\* screen \***

### Configuration de l'adresse IP statique

Le serveur étant destiné à devenir un contrôleur de domaine, il doit disposer d'une adresse IP statique.

Depuis la fenêtre `Network Connections`, nous avons effectué un clic droit sur l'interface `Ethernet`, puis sélectionné `Properties`.

Nous avons ensuite ouvert les propriétés de :

`Internet Protocol Version 4 (TCP/IPv4)`

Nous avons désactivé l'attribution automatique de l'adresse IP afin de renseigner manuellement les paramètres réseau.

Les paramètres utilisés sont les suivants :

| Paramètre | Valeur |
|---|---|
| Nom du serveur | DC-G02 |
| VLAN | 20 |
| Adresse IP | 10.2.0.10 |
| Masque de sous-réseau | 255.255.255.0 |
| Réseau | 10.2.0.0/24 |
| Gateway | 10.2.0.1 |
| DNS préféré | 10.2.0.10 |
| DNS secondaire | Aucun |

L'adresse `10.2.0.10` a été choisie en dehors de la plage DHCP de pfSense, comprise entre `10.2.0.100` et `10.2.0.200`.

Nous avons configuré le serveur pour utiliser sa propre adresse IP comme serveur DNS, puisqu'il hébergera par la suite le service DNS nécessaire au fonctionnement d'Active Directory.

La résolution DNS sera opérationnelle après l'installation et la configuration de ce service.

**\* screen \***

### Vérification de la connectivité réseau

Après avoir appliqué les paramètres réseau, nous avons ouvert l'invite de commandes Windows (`cmd`).

Pour vérifier la communication entre le serveur Windows et la passerelle pfSense, nous avons exécuté :

```cmd
ping 10.2.0.1
```

La passerelle a correctement répondu aux requêtes ICMP.

Ce test permet de confirmer que :

- Le pilote réseau VirtIO fonctionne.
- La carte réseau virtuelle est opérationnelle.
- La configuration du bridge `vmnets` et du VLAN 20 permet d'atteindre la passerelle.
- Le serveur Windows communique avec pfSense.

Le serveur `DC-G02` dispose désormais d'une configuration réseau fonctionnelle et est prêt pour l'installation des rôles Windows Server.

**\* screen \***

---

## Travail restant à réaliser

- Installer les rôles AD DS, DNS, DHCP et File Sharing
- Promouvoir le serveur en contrôleur de domaine et créer le domaine `.lab`
- Redémarrer le serveur
- Vérifier le fonctionnement d'Active Directory et du DNS avec `dcdiag` et `dcdiag /test:DNS`
- Vérifier la configuration DNS et DHCP
- Éviter les conflits entre le DHCP Windows et celui de pfSense
- Vérifier l'état de la VM 104 (`VM-winclient`) avant de créer une nouvelle VM
- Installer et configurer la deuxième machine Windows Server 2025 si nécessaire
- Placer la deuxième VM dans un autre sous-réseau
- Vérifier la communication entre les deux VM
- Créer les OU `users`, `Groups` et `Computers`
- Créer un utilisateur et le groupe `students`
- Ajouter l'utilisateur au groupe `students`
- Configurer le DNS du client
- Joindre la deuxième VM au domaine Active Directory
- Déplacer le client dans l'OU `Computers`
- Tester la connexion avec le compte utilisateur du domaine
- Configurer les GPO pour NTP, les mots de passe et l'accès RDP
- Vérifier l'application des GPO
- Répondre aux questions théoriques sur FSMO, GPO et les groupes Active Directory
- Effectuer la validation finale du TP
- Ajouter les screenshots au wiki

---

> Rapport partiellement reformulé à l'aide de ChatGPT.
