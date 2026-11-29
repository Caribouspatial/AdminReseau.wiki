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

La taille du disque a été limitée à 40 Gio afin de respecter la consigne du laboratoire imposant un maximum de 50 Gio par machine Windows.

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

Nous avons conservé temporairement la machine dans le groupe de travail `WORKGROUP`, puisque le domaine Active Directory n'avait pas encore été créé.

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

## Installation des rôles Windows Server

Depuis Server Manager, nous avons accédé à :

`Server Manager > Manage > Add Roles and Features`

Nous avons installé les rôles nécessaires au fonctionnement de notre infrastructure Active Directory.

| Rôle | Fonction |
|---|---|
| Active Directory Domain Services (AD DS) | Gestion centralisée des utilisateurs, ordinateurs et ressources du domaine |
| DNS Server | Résolution des noms et localisation des services Active Directory |
| DHCP Server | Attribution automatique des paramètres réseau |

Le rôle `File and Storage Services` est également visible dans Server Manager. La présence du service spécifique `File Server`, nécessaire au partage de fichiers, reste à confirmer.

**\* screen \***

## Promotion du serveur en contrôleur de domaine

Après l'installation des rôles, nous avons promu le serveur `DC-G02` en contrôleur de domaine.

Nous avons créé une nouvelle forêt Active Directory avec le nom de domaine suivant :

`g02.lab`

Les paramètres de notre domaine sont les suivants :

| Paramètre | Valeur |
|---|---|
| Nom du domaine | g02.lab |
| Nom du contrôleur de domaine | DC-G02 |
| Nom DNS complet (FQDN) | dc-g02.g02.lab |
| Adresse IP | 10.2.0.10 |
| Réseau | 10.2.0.0/24 |

Après la promotion, le serveur a redémarré afin d'appliquer les modifications.

Nous avons ensuite accédé à Server Manager pour vérifier la présence des différents rôles.

**\* screen \***

## Vérification du fonctionnement d'Active Directory

### Diagnostic du contrôleur de domaine

Afin de vérifier le fonctionnement du contrôleur de domaine, nous avons ouvert une invite de commandes en tant qu'administrateur.

Nous avons exécuté la commande suivante :

```cmd
dcdiag
```

Cette commande permet d'effectuer différents tests sur le contrôleur de domaine et de détecter d'éventuels problèmes liés aux services Active Directory.

Les principaux résultats observés sont les suivants :

| Test | Résultat |
|---|---|
| Advertising | Réussi |
| SysVolCheck | Réussi |
| NetLogons | Réussi |
| Replications | Réussi |
| RidManager | Réussi |
| Services | Réussi |
| VerifyReferences | Réussi |
| DFSREvent | Échec |
| SystemLog | Échec |

La majorité des tests principaux ont réussi.

Cependant, certaines erreurs et certains avertissements ont été détectés dans les journaux système, notamment concernant :

- Le service DHCP et son autorisation dans Active Directory.
- La synchronisation horaire.
- L'authentification Kerberos.
- Le service Netlogon.
- La réplication DFS.
- L'application des stratégies de groupe.

Plusieurs événements remontaient à la période de promotion du serveur en contrôleur de domaine.

Ces erreurs devront être examinées lors de la validation finale afin de déterminer si elles sont temporaires ou toujours présentes.

**\* screen \***

### Vérification du service DNS

Nous avons ensuite effectué un diagnostic spécifique au service DNS :

```cmd
dcdiag /test:DNS
```

Les résultats obtenus indiquent :

```text
DC-G02 passed test DNS
g02.lab passed test DNS
```

Les tests DNS du contrôleur de domaine et du domaine Active Directory ont donc réussi.

**\* screen \***

### Vérification de la résolution DNS

Nous avons également vérifié la résolution du nom du contrôleur de domaine avec la commande suivante :

```cmd
nslookup dc-g02.g02.lab
```

Le résultat obtenu est le suivant :

```text
Name:    dc-g02.g02.lab
Address: 10.2.0.10
```

Un délai d'attente initial a été observé lors de l'exécution de la commande.

Cependant, le nom DNS du contrôleur de domaine a correctement été résolu vers son adresse IP.

Le service DNS est donc capable de résoudre le nom du contrôleur de domaine. Le délai d'attente initial reste à examiner.

**\* screen \***

## Configuration du serveur DHCP

### Finalisation de la configuration DHCP

Après l'installation du rôle DHCP, une notification était présente dans Server Manager afin de finaliser sa configuration.

Nous avons accédé à :

`Server Manager > Notifications > Complete DHCP configuration`

Cette configuration permet notamment de créer les groupes de sécurité nécessaires au service DHCP et d'autoriser le serveur dans Active Directory.

Nous avons finalisé cette configuration avec le compte administrateur du domaine.

**\* screen \***

### Vérification de la console DHCP

Depuis Server Manager, nous avons ouvert la console d'administration DHCP :

`Server Manager > Tools > DHCP`

Le serveur suivant était présent dans la console :

`dc-g02.g02.lab`

Nous avons vérifié sa présence ainsi que les options d'administration disponibles.

**\* screen \***

### Vérification de l'autorisation DHCP

Afin de confirmer que le serveur DHCP était correctement autorisé dans Active Directory, nous avons ouvert PowerShell en tant qu'administrateur.

Nous avons exécuté la commande suivante :

```powershell
Get-DhcpServerInDC
```

Le résultat obtenu est le suivant :

| IPAddress | DnsName |
|---|---|
| 10.2.0.10 | dc-g02.g02.lab |

Cette commande confirme que le serveur DHCP est correctement enregistré et autorisé dans Active Directory.

**\* screen \***

### Prévention des conflits DHCP

Le pare-feu pfSense dispose déjà d'un service DHCP configuré sur le VLAN 20.

Sa plage d'adresses est comprise entre :

- Adresse de début : `10.2.0.100`
- Adresse de fin : `10.2.0.200`

Afin d'éviter la présence de deux serveurs DHCP distribuant simultanément des adresses IP sur le même réseau, nous n'avons pas créé de plage DHCP sur Windows Server.

Le rôle DHCP Windows est installé et autorisé dans Active Directory, mais aucune plage de distribution Windows n'a été activée à ce stade.

## Organisation d'Active Directory

### Création des unités organisationnelles

Afin d'organiser les différents objets du domaine, nous avons ouvert la console Active Directory Users and Computers depuis :

`Server Manager > Tools > Active Directory Users and Computers`

Nous avons développé le domaine :

`g02.lab`

Nous avons initialement tenté de créer les unités organisationnelles directement à la racine du domaine.

Cependant, Windows possède déjà des conteneurs système nommés `Users` et `Computers`.

La création d'une unité organisationnelle portant un nom identique au même emplacement a provoqué une erreur.

**\* screen \***

Afin de conserver les noms demandés dans le laboratoire sans modifier les conteneurs système existants, nous avons créé une unité organisationnelle parente nommée :

`G02`

Pour cela, nous avons effectué un clic droit sur le domaine :

`g02.lab > New > Organizational Unit`

Nous avons ensuite créé les trois unités organisationnelles suivantes à l'intérieur de `G02` :

| OU | Fonction |
|---|---|
| users | Contient les comptes utilisateurs |
| Groups | Contient les groupes Active Directory |
| Computers | Contient les ordinateurs membres du domaine |

Nous avons conservé l'option de protection contre la suppression accidentelle.

L'arborescence obtenue est la suivante :

```text
g02.lab
└── G02
    ├── users
    ├── Groups
    └── Computers
```

Cette organisation permet de séparer les différents types d'objets et facilitera l'application des stratégies de groupe.

**\* screen \***

### Création du groupe students

Dans l'unité organisationnelle `Groups`, nous avons créé un nouveau groupe Active Directory.

Pour cela, nous avons effectué un clic droit sur :

`G02 > Groups > New > Group`

Nous avons configuré le groupe avec les paramètres suivants :

| Paramètre | Valeur |
|---|---|
| Group name | students |
| Group scope | Global |
| Group type | Security |

Le groupe `students` permettra d'attribuer des droits communs aux utilisateurs étudiants du domaine.

Le choix d'un groupe de sécurité permet notamment de l'utiliser pour attribuer des autorisations d'accès aux ressources et aux services Windows.

**\* screen \***

### Création d'un utilisateur du domaine

Dans l'unité organisationnelle `users`, nous avons créé un nouveau compte utilisateur nominatif.

Pour cela, nous avons effectué un clic droit sur :

`G02 > users > New > User`

Nous avons renseigné les informations nécessaires à la création du compte :

- Prénom.
- Nom.
- Identifiant de connexion.
- Mot de passe.

Le compte utilisateur appartient au domaine `g02.lab`.

Il pourra être utilisé pour ouvrir une session sur une machine membre du domaine Active Directory.

**\* screen \***

### Ajout de l'utilisateur au groupe students

Après avoir créé le compte utilisateur, nous avons ouvert ses propriétés.

Dans l'onglet :

`Member Of`

Nous avons sélectionné :

`Add`

Nous avons renseigné le nom du groupe :

`students`

Nous avons ensuite utilisé l'option `Check Names` afin de vérifier que le groupe était correctement reconnu par Active Directory.

Après validation, les groupes suivants étaient présents dans les propriétés de l'utilisateur :

| Groupe | Emplacement |
|---|---|
| Domain Users | g02.lab/Users |
| students | g02.lab/G02/Groups |

L'utilisateur appartient donc correctement au groupe `students`.

L'organisation actuelle de notre domaine est la suivante :

```text
g02.lab
└── G02
    ├── users
    │   └── Utilisateur étudiant
    ├── Groups
    │   └── students
    └── Computers
```

**\* screen \***

## Préparation du deuxième sous-réseau

Le laboratoire impose l'utilisation de deux machines Windows Server 2025 placées dans des sous-réseaux différents.

Notre premier serveur, `DC-G02`, est actuellement configuré sur le VLAN 20.

Afin de respecter cette consigne, nous avons commencé à préparer un deuxième VLAN sur pfSense.

### Connexion à pfSense

Depuis le Jump Server, nous avons accédé à l'interface web de pfSense.

Nous avons ensuite ouvert :

`Interfaces > Assignments`

Les interfaces suivantes étaient présentes :

| Interface | Port réseau |
|---|---|
| WAN | vtnet0 |
| LAN | vtnet1 |
| OPT1 | vtnet2 |
| VMNet | VLAN 20 sur vtnet2 |

Le VLAN 20 est utilisé par le premier serveur Windows.

**\* screen \***

### Création du VLAN 30

Depuis pfSense, nous avons accédé à :

`Interfaces > Assignments > VLANs`

Nous avons préparé un nouveau VLAN avec les paramètres suivants :

| Paramètre | Valeur |
|---|---|
| Parent Interface | vtnet2 (OPT1) |
| VLAN Tag | 30 |
| Description | vlan30 |

Ce nouveau VLAN permettra de séparer le réseau de la deuxième machine Windows de celui du contrôleur de domaine.

Nous avons ensuite associé ce VLAN à une nouvelle interface nommée `VMNet30`.

**\* screen \***

### Configuration prévue de l'interface VMNet30

La configuration réseau retenue pour cette nouvelle interface est la suivante :

| Paramètre | Valeur |
|---|---|
| Interface | VMNet30 |
| VLAN | 30 |
| IPv4 Configuration Type | Static IPv4 |
| IPv4 Address | 10.2.1.1 |
| Masque | /24 |
| Réseau | 10.2.1.0/24 |
| IPv6 | None |
| Upstream Gateway | None |

Le pare-feu pfSense assurera le routage entre les deux sous-réseaux.

| Réseau | VLAN | Passerelle |
|---|---|---|
| 10.2.0.0/24 | 20 | 10.2.0.1 |
| 10.2.1.0/24 | 30 | 10.2.1.1 |

L'interface `VMNet30` est visible dans les onglets du pare-feu pfSense.

La configuration effective de son adresse IP reste à vérifier.

**\* screen \***

### Configuration des règles de pare-feu

Afin de permettre la communication entre les deux machines Windows, nous devons autoriser le trafic nécessaire entre les deux VLAN.

Depuis pfSense, nous avons accédé à :

`Firewall > Rules`

Nous avons vérifié la présence des interfaces `VMNET` et `VMNET30`.

Une règle autorisant le trafic IPv4 était déjà présente sur l'interface `VMNET`.

Cette règle permet la circulation du trafic provenant du premier réseau.

**\* screen \***

La règle prévue pour le deuxième réseau est la suivante :

| Paramètre | Valeur |
|---|---|
| Interface | VMNET30 |
| Action | Pass |
| Address Family | IPv4 |
| Protocol | Any |
| Source | VMNET30 net |
| Destination | Any |
| Description | Allow VMNet30 traffic |

Cette règle est prévue pour faciliter les communications et les tests dans le cadre du laboratoire.

Son enregistrement et son application effective restent à vérifier.

Il faudra également vérifier que le VLAN 30 est correctement transporté par l'infrastructure réseau virtuelle de Proxmox.

## Préparation de la deuxième machine Windows Server

### Vérification des machines virtuelles existantes

Avant de créer une nouvelle machine virtuelle, nous avons vérifié les machines déjà présentes sur notre infrastructure Proxmox.

Les machines suivantes étaient notamment disponibles :

| VM ID | Nom |
|---|---|
| 102 | DC-G02 |
| 103 | VM-winsrv |
| 104 | VM-winclient |

Afin d'éviter de créer inutilement une nouvelle machine virtuelle, nous avons décidé d'examiner la possibilité de réutiliser la VM `103`.

Depuis Proxmox, nous avons accédé à :

`hyps0201 > 103 (VM-winsrv) > Hardware`

Les paramètres matériels observés avant modification sont les suivants :

| Paramètre | Valeur |
|---|---|
| VM ID | 103 |
| Nom | VM-winsrv |
| Hyperviseur | hyps0201 |
| Mémoire | 2048 Mio |
| Processeur | 4 vCPU |
| BIOS | SeaBIOS |
| Machine | i440fx |
| Contrôleur SCSI | VirtIO SCSI single |
| Disque | 48 Gio |
| Stockage | lvm-san02 |
| Image ISO | isoWin.iso |
| Modèle réseau | VirtIO |
| Bridge initial | migration |

Le disque de 48 Gio respecte la limite de 50 Gio imposée par le laboratoire.

Cependant, le bridge `migration` n'est pas destiné au réseau des machines virtuelles Windows.

La configuration réseau de cette machine devra donc être adaptée.

**\* screen \***

### Configuration réseau prévue pour la deuxième VM

La deuxième machine Windows devra être connectée au bridge `vmnets` et utiliser le VLAN 30.

La configuration prévue est la suivante :

| Paramètre | Valeur |
|---|---|
| Bridge | vmnets |
| Modèle réseau | VirtIO |
| VLAN Tag | 30 |
| Réseau | 10.2.1.0/24 |
| Adresse IP proposée | 10.2.1.10 |
| Masque | 255.255.255.0 |
| Passerelle | 10.2.1.1 |
| DNS préféré | 10.2.0.10 |

L'adresse `10.2.1.10` est une adresse proposée qui devra être vérifiée avant son attribution.

Le serveur DNS utilisé par cette deuxième machine sera le contrôleur de domaine `DC-G02`.

Cette configuration est nécessaire pour permettre la résolution du domaine `g02.lab` et l'intégration de la machine dans Active Directory.

### Problème de démarrage de la deuxième VM

Nous avons démarré la machine virtuelle `103` depuis Proxmox afin de vérifier si Windows Server était déjà installé.

Cependant, la machine est restée bloquée sur le logo Windows pendant plusieurs minutes.

**\* screen \***

Afin d'isoler le problème, nous avons arrêté les machines virtuelles `102` et `103`.

Nous avons ensuite redémarré uniquement la VM `103`.

Cette manipulation permet de vérifier si le démarrage de la deuxième machine est affecté par les ressources disponibles sur l'hyperviseur.

La cause exacte du blocage n'a pas encore été identifiée.

Plusieurs éléments restent à vérifier :

- La quantité de mémoire vive disponible.
- La configuration matérielle de la VM.
- L'ordre de démarrage.
- La présence des pilotes VirtIO.
- L'état de l'installation de Windows Server.
- La configuration du disque virtuel.

L'installation effective de Windows Server 2025 sur la deuxième machine n'est pas encore confirmée.

---

## État actuel de l'infrastructure

### Contrôleur de domaine

| Paramètre | Valeur |
|---|---|
| VM ID | 102 |
| Nom | DC-G02 |
| Système | Windows Server 2025 |
| Domaine | g02.lab |
| FQDN | dc-g02.g02.lab |
| Adresse IP | 10.2.0.10 |
| VLAN | 20 |
| Passerelle | 10.2.0.1 |
| DNS | 10.2.0.10 |
| AD DS | Installé |
| DNS Server | Installé et testé |
| DHCP Server | Installé et autorisé |
| File Server | À confirmer |

### Deuxième machine Windows

| Paramètre | Valeur prévue |
|---|---|
| VM ID | 103 |
| Nom Proxmox | VM-winsrv |
| Système | Windows Server 2025 |
| Adresse IP proposée | 10.2.1.10 |
| VLAN | 30 |
| Passerelle | 10.2.1.1 |
| DNS | 10.2.0.10 |
| Domaine | g02.lab |
| État | Configuration en cours |

### Schéma réseau cible

```text
                       pfSense
                           |
              +------------+------------+
              |                         |
           VLAN 20                   VLAN 30
         10.2.0.0/24               10.2.1.0/24
              |                         |
      Gateway 10.2.0.1          Gateway 10.2.1.1
              |                         |
        VM 102 - DC-G02          VM 103 - Windows
          10.2.0.10             10.2.1.10 (prévu)
              |                         |
            AD DS                       |
             DNS  <---------------------+
            DHCP

                 Domaine : g02.lab
```

Ce schéma représente l'architecture cible du laboratoire. La communication entre les deux sous-réseaux et l'intégration de la deuxième machine restent à valider.

---

## Travail restant à réaliser

### Deuxième machine Windows Server

- [ ] Résoudre le problème de démarrage de la VM 103.
- [ ] Vérifier si Windows Server 2025 est déjà installé.
- [ ] Augmenter la mémoire vive si nécessaire.
- [ ] Ajouter l'image ISO VirtIO si nécessaire.
- [ ] Terminer l'installation de Windows Server 2025 si nécessaire.
- [ ] Installer les pilotes VirtIO nécessaires.
- [ ] Configurer le nom de la deuxième machine.
- [ ] Configurer son fuseau horaire.
- [ ] Configurer le bridge `vmnets`.
- [ ] Configurer le VLAN 30.
- [ ] Configurer une adresse IP statique.
- [ ] Configurer la passerelle `10.2.1.1`.
- [ ] Configurer le serveur DNS `10.2.0.10`.

### Configuration réseau et pfSense

- [ ] Vérifier la configuration de l'interface VMNet30.
- [ ] Vérifier son adresse IP `10.2.1.1/24`.
- [ ] Vérifier la règle de pare-feu du VLAN 30.
- [ ] Vérifier le transport du VLAN 30 dans Proxmox.
- [ ] Redémarrer le contrôleur de domaine DC-G02.
- [ ] Vérifier la communication entre les deux sous-réseaux.
- [ ] Vérifier la résolution DNS depuis la deuxième machine.

### Intégration au domaine Active Directory

- [ ] Joindre la deuxième machine au domaine `g02.lab`.
- [ ] Redémarrer la deuxième machine.
- [ ] Vérifier sa présence dans Active Directory.
- [ ] Déplacer son objet ordinateur dans l'OU `G02/Computers`.
- [ ] Tester l'ouverture de session avec l'utilisateur étudiant.
- [ ] Vérifier l'appartenance de l'utilisateur au groupe `students`.

### Configuration des stratégies de groupe (GPO)

- [ ] Configurer la synchronisation horaire NTP.
- [ ] Configurer la stratégie de complexité des mots de passe.
- [ ] Configurer les autorisations RDP pour le groupe `students`.
- [ ] Appliquer les stratégies de groupe.
- [ ] Vérifier leur application sur la machine membre.
- [ ] Tester la connexion RDP avec l'utilisateur du domaine.

### Vérifications finales

- [ ] Vérifier l'installation du service File Server.
- [ ] Vérifier la console DNS et les zones du domaine.
- [ ] Vérifier les erreurs DFSREvent et SystemLog.
- [ ] Vérifier la synchronisation horaire.
- [ ] Relancer la commande `dcdiag`.
- [ ] Relancer la commande `dcdiag /test:DNS`.
- [ ] Vérifier le fonctionnement global d'Active Directory.
- [ ] Vérifier le fonctionnement du DHCP.
- [ ] Vérifier la communication entre les deux machines Windows.
- [ ] Vérifier l'absence de conflit DHCP avec pfSense.

### Questions théoriques

- [ ] Expliquer la signification de FSMO.
- [ ] Expliquer le fonctionnement et l'utilité des rôles FSMO.
- [ ] Présenter les cinq rôles FSMO.
- [ ] Expliquer le rôle et l'utilité des GPO.
- [ ] Expliquer la différence entre les groupes de sécurité et les groupes de distribution.
- [ ] Expliquer les différentes portées des groupes Active Directory : Domain Local, Global et Universal.

### Finalisation du rapport

- [ ] Ajouter les captures d'écran manquantes.
- [ ] Compléter les étapes restantes dans le wiki.
- [ ] Mettre à jour le schéma réseau définitif.
- [ ] Effectuer la validation finale du TP3.

---

> Rapport partiellement reformulé à l'aide de ChatGPT.