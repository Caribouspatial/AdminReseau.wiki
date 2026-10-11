# Installation et configuration de pfSense

## Installation de pfSense

Nous avons commencé par nous connecter à l'interface Proxmox de l'EPHEC via `https://hyp-01.lab.ephec-ti.be`.

Après avoir modifié le mot de passe par défaut, nous avons démarré la machine virtuelle du pare-feu.

Dans l'onglet **Hardware**, nous avons identifié les interfaces réseau grâce à leurs adresses MAC afin de distinguer les réseaux WAN, Management et VMNet.

Nous avons ensuite lancé l'installation de pfSense CE depuis la console Proxmox.

Pendant l'installation, nous avons configuré l'interface WAN avec les paramètres suivants :

- Adresse IP : `172.31.90.2/24`
- Gateway : `172.31.90.254`
- DNS : `172.31.90.254`

Une fois l'installation terminée, nous avons redémarré la machine virtuelle.

## Configuration des interfaces réseau

Depuis la console pfSense, nous avons attribué les interfaces réseau :

| Interface | Réseau | Adresse IP |
|---|---|---|
| WAN (vtnet0) | stuWan | 172.31.90.2/24 |
| LAN (vtnet1) | stuMgm | 172.31.80.202/24 |
| OPT1 (vtnet2) | stuVmNet | Pas d'adresse IP directe |

### Accès à l'interface web de pfSense

Pour accéder à pfSense, nous sommes passés par le Jump Server à l'aide du Bureau à distance Windows :

1. Appuyer sur `Win + R` et saisir `mstsc`.
2. Entrer l'adresse `193.190.65.82:33891`.
3. Se connecter au Jump Server avec les identifiants fournis.
4. Ouvrir Firefox depuis le Jump Server.
5. Accéder à pfSense via `https://172.31.80.202`.

L'assistant de configuration a permis de finaliser les paramètres et de modifier le mot de passe administrateur.

## Création et configuration du VLAN

Dans `Interfaces > Assignments > VLANs`, nous avons créé un VLAN pour séparer le réseau de nos futures machines virtuelles.

- Parent Interface : `vtnet2 (OPT1)`
- VLAN Tag : `20`
- Description : `vlan20`

Dans `Interfaces > Assignments`, nous avons ensuite ajouté ce VLAN comme nouvelle interface.

L'interface créée automatiquement sous le nom **OPT2** a été renommée **VMNet**.

Nous l'avons activée et configurée avec l'adresse IPv4 statique `10.2.0.1/24`, qui servira de passerelle aux futures machines virtuelles.

## Configuration du Firewall

Dans `Firewall > Rules > VMNet`, nous avons ajouté une règle permettant d'autoriser le trafic IPv4 provenant de VMNet.

- Action : `Pass`
- Protocol : `Any`
- Source : `Any`
- Destination : `Any`
- Description : `Allow VMNet traffic`

Nous avons enregistré et appliqué la règle.

## Configuration du DHCP

Dans `Services > DHCP Server > VMNet`, nous avons activé le serveur DHCP pour distribuer automatiquement les adresses IP aux futures machines virtuelles.

- Réseau : `10.2.0.0/24`
- Plage DHCP : `10.2.0.100` à `10.2.0.200`
- DNS : `10.2.0.1`
- Gateway : `10.2.0.1`

Nous avons ensuite enregistré et appliqué les modifications.

# Validation

Pour vérifier notre configuration, nous avons effectué deux tests :

- **Accès à pfSense :** nous avons réussi à accéder à l'interface web via `172.31.80.202` depuis le Jump Server.
- **Connectivité Internet :** dans `Diagnostics > Ping`, nous avons effectué un ping vers `www.google.com` en utilisant l'interface WAN.

Le ping a retourné **5 paquets reçus sur 5 envoyés, avec 0 % de perte**.

**Capture du ping :**

<img width="1325" height="1040" alt="validationtp1page9" src="https://github.com/user-attachments/assets/303d0a7f-2012-43ad-b77b-79d0443ad992" />

La validation est donc réussie : nous accédons à l'interface web de pfSense et le pare-feu communique correctement avec Internet. La validation du VLAN avec les futures machines virtuelles sera réalisée plus tard.

---
## Installation de la VM Proxmox
 
L'installation se fait sur le disque de 8 Go et il faut suivre les indications de l'installateur graphique avec les informations suivantes :
 
- IP hyp 1 : 172.31.80.2 /24
- FQDN : hyps0201.lab.ephec-ti.be
- Gateway : 172.31.80.254
- DNS : 172.31.80.254

Se connecter au serveur jump pour la configuration.
 
## Configuration de la VM Proxmox
 
### Création des ponts Linux
 
vmnets : connexion LAN liée à stuVmNets par le port nic1, avec VLAN activé.
 
<img src="https://github.com/user-attachments/assets/e6b8d649-0aae-4914-887e-ff57a80662a1" width="700" alt="Configuration du pont Linux vmnets">

Bien appliquer les changements.
 
### Création du volume ZFS
 
Aller dans l'onglet Disques de hyps0201 et créer un ZFS (RAID 1) avec les 2 stockages de 16 Go.
 
<img src="https://github.com/user-attachments/assets/db1d6a1d-fe4c-4752-aa17-6c0edc30ecbc" width="700" alt="Création du ZFS en RAID 1">

<img src="https://github.com/user-attachments/assets/04095cd5-5615-4b01-9440-20fbacc1a07a" width="700" alt="Volume ZFS créé">

### Télécharger l'ISO Debian
 
Aller dans le stockage local de hyps0201, puis dans ISO Images, et télécharger par URL en insérant le lien suivant :
 
https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso
 
Ce lien ne fonctionne plus, car la version actuelle (« current ») de Debian n'est plus la 13.1.0 mais la 13.7.0.
 
[Lien correct](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.7.0-amd64-netinst.iso)
 
<img src="https://github.com/user-attachments/assets/a3938fd8-c42d-4eae-b15a-7c300dacf0cd" width="700" alt="Téléchargement de l'ISO Debian par URL">

Téléchargement complété :
 
<img src="https://github.com/user-attachments/assets/f34ff93d-faef-4a8b-a0cb-b739f27299ac" width="700" alt="ISO Debian téléchargée">

## Validation de la configuration Proxmox
 
Créer un VLAN Linux avec les paramètres suivants :
 
- Nom : vmnets.20 (ce qui lui donne automatiquement le tag VLAN 20)
- IP : 10.2.0.253/24

Appliquer les changements.
 
Pinger la gateway 10.2.0.1 depuis le shell de hyps0201.
 
<img src="https://github.com/user-attachments/assets/b0c3079a-3ee1-417a-bcdc-4f229a3d0084" width="700" alt="Ping de la gateway 10.2.0.1 depuis hyps0201">

Ensuite, supprimer l'interface VLAN.
 
## Déploiement de VM
 
Utiliser ce bouton :
 
<img src="https://github.com/user-attachments/assets/b304ba4b-e4d5-4d48-8a59-1e3befcc3625" width="126" alt="Bouton de création de VM">

Limiter la taille à 8 Go, changer le BUS/DEVICE en VirtIO Block, désactiver le firewall, remplacer le port par vmnets et mettre le tag VLAN 20 (le VLAN associé au firewall).
 
<img src="https://github.com/user-attachments/assets/6b426964-fd9a-4541-80fa-cd6b508cf358" width="700" alt="Paramètres de la VM : disque, réseau et VLAN">

La VM se lance et, dans la console, on arrive directement sur le BIOS d'installation.
 
<img src="https://github.com/user-attachments/assets/89b413ce-53e5-41eb-b077-cd35b9026a05" width="700" alt="Console de la VM au démarrage de l'installation">

Ping vers 8.8.8.8 réussi : la VM a accès à Internet.
 
<img src="https://github.com/user-attachments/assets/49d82adf-ac4e-473e-acac-52387bae07aa" width="700" alt="Ping vers 8.8.8.8 réussi depuis la VM">


> Rapport partiellement reformulé à l'aide de ChatGPT et ClaudeAi.