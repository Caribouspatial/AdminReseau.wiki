
# TP2 — Clustering et SAN avec Proxmox

## Installation du deuxième hyperviseur

Nous avons commencé par installer un deuxième hyperviseur Proxmox afin de pouvoir créer un cluster avec les deux serveurs.

L'installation de `hyps0202` a été réalisée de la même manière que celle de `hyps0201` lors du TP1.

Les paramètres réseau utilisés sont les suivants :

| Paramètre | Valeur |
|---|---|
| Nom | hyps0202 |
| Adresse IP | 172.31.80.102/24 |
| Gateway | 172.31.80.254 |
| DNS | 172.31.80.254 |
| Interface web | https://172.31.80.102:8006 |

Nous avons ensuite accédé à l'interface web de Proxmox depuis le Jump Server.

## Configuration des interfaces réseau

Sur les deux hyperviseurs, nous avons configuré trois Linux bridges supplémentaires afin de séparer les différents types de trafic.

- `san` : communication avec le stockage SAN.
- `migration` : communication entre les hyperviseurs pour les migrations.
- `vmnets` : réseau utilisé par les machines virtuelles.

Les interfaces ont été associées aux cartes réseau physiques correspondantes.

### Configuration du réseau SAN

Le pont `san` permet aux deux hyperviseurs d'accéder au stockage partagé via iSCSI.

Nous avons configuré les adresses IP suivantes :

| Hyperviseur | Adresse IP |
|---|---|
| hyps0201 | 10.250.0.2/24 |
| hyps0202 | 10.250.0.102/24 |

Le MTU a été défini à `9000` pour le réseau SAN.

### Configuration du réseau de migration

Le pont `migration` a été configuré pour permettre les communications entre les deux hyperviseurs lors du déplacement des machines virtuelles.

| Hyperviseur | Adresse IP |
|---|---|
| hyps0201 | 10.250.1.2/24 |
| hyps0202 | 10.250.1.102/24 |

### Configuration du réseau des VM

Le pont `vmnets` a été associé à l'interface physique du réseau des machines virtuelles.

Nous n'avons pas attribué d'adresse IP à ce pont et avons activé la prise en charge des VLAN.

Une fois les ponts configurés, nous avons appliqué les changements réseau sur les deux hyperviseurs.

<img width="1650" height="524" alt="c1-reseaux" src="https://github.com/user-attachments/assets/d47b8bb9-8648-4e8c-ab0e-2417328f323f" />


## Création du cluster Proxmox

Depuis l'interface web de `hyps0201`, nous avons créé un cluster dans :

`Datacenter > Cluster > Create Cluster`

Nous avons utilisé les paramètres suivants :

- Nom du cluster : `cluster-g02`
- Réseau du cluster : `migration`

Après la création du cluster, nous avons récupéré les informations de connexion dans `Join Information`.

Depuis `hyps0202`, nous avons ensuite utilisé l'option `Join Cluster` afin de rejoindre le cluster existant.

Une fois l'opération terminée, les deux hyperviseurs apparaissent dans le même Datacenter Proxmox.

Cela permet de gérer les machines virtuelles des deux serveurs depuis une interface commune.

<img width="1572" height="418" alt="c2-cluster" src="https://github.com/user-attachments/assets/6ee39833-0efc-46ca-b545-008f5a111a1f" />

## Configuration du stockage SAN

Pour permettre aux deux hyperviseurs d'accéder à un stockage commun, nous avons configuré un SAN utilisant le protocole iSCSI.

### Ajout du stockage iSCSI

Dans `Datacenter > Storage > Add > iSCSI`, nous avons ajouté le stockage en renseignant l'adresse du portail SAN et en sélectionnant la cible correspondant à notre groupe.

Nous avons également vérifié que le stockage était accessible depuis les deux nœuds du cluster.

Le stockage iSCSI apparaît sous le nom `iscsi-san02`.

### Création du stockage LVM partagé

Nous avons ensuite créé un stockage LVM basé sur le disque iSCSI.

Dans `Datacenter > Storage > Add > LVM`, nous avons sélectionné :

- Stockage de base : `iscsi-san02`
- Groupe de volumes : `san02`
- Nom du stockage : `lvm-san02`
- Option `Shared` : activée
- Nœuds : tous les hyperviseurs

Le stockage LVM partagé permet de conserver les disques virtuels sur le SAN, accessibles depuis les deux hyperviseurs.

Ainsi, une VM peut être déplacée d'un hyperviseur à l'autre sans devoir recopier son disque lorsque celui-ci se trouve sur le stockage partagé.

<img width="1572" height="418" alt="c3-stockage" src="https://github.com/user-attachments/assets/7d2fcdc4-895e-4cfa-95b9-3b3717f884ae" />

## Migration d'une machine virtuelle

Nous avons ensuite testé la migration de la VM 100 depuis `hyps0201` vers `hyps0202`.

Pour cela, nous avons sélectionné la VM 100 dans Proxmox, puis utilisé l'option `Migrate`.

Nous avons choisi :

- Nœud de destination : `hyps0202`
- Stockage de destination : `lvm-san02`

Lors des premiers essais, le démarrage de la VM a échoué, car le pont réseau `vmnets` n'était pas correctement disponible sur le deuxième hyperviseur.

Après avoir vérifié et corrigé la configuration réseau, nous avons pu démarrer la VM sur `hyps0202`.

Cependant, la console affichait ensuite le message :

`Boot failed: not a bootable disk`

Cela indiquait que le disque était détecté, mais qu'aucun système amorçable n'était trouvé.

Nous avons vérifié la configuration de la VM ainsi que les volumes présents sur le stockage SAN, sans supprimer les données existantes.

## Installation et démarrage de Debian

Pour disposer d'une deuxième machine virtuelle Debian, nous avons créé la VM 101 sur `hyps0202`.

Nous avons utilisé l'image ISO de Debian 13, déjà téléchargée lors du TP précédent.

Dans les paramètres matériels de la VM, nous avons configuré un disque SCSI sur le stockage `iscsi-san02`.

Le disque utilisé avait une capacité de 500 Go.

Nous avons ensuite lancé l'installation de Debian depuis la console Proxmox.

Pendant l'installation, nous avons sélectionné le disque destiné à recevoir le système d'exploitation et configuré son partitionnement.

Après l'installation, nous avons vérifié l'ordre de démarrage dans :

`VM 101 > Options > Boot Order`

Le disque contenant Debian doit être placé avant le lecteur CD/DVD afin que la VM démarre sur le système installé plutôt que sur l'ISO.

La VM a finalement démarré correctement et nous avons pu accéder à Debian depuis la console Proxmox.

<img width="906" height="418" alt="c4-debian" src="https://github.com/user-attachments/assets/560b3662-ac85-42ca-8ec9-3b5c9ce8d366" />

# Validation

Pour valider la configuration, nous avons vérifié le fonctionnement du cluster, du stockage partagé et des machines virtuelles.

Les deux hyperviseurs sont présents dans le même cluster Proxmox.

Le stockage SAN est accessible et les volumes nécessaires aux machines virtuelles ont été créés.

Nous avons également pu déplacer la VM 100 vers le deuxième hyperviseur et démarrer une machine virtuelle Debian.

Le fonctionnement du cluster peut être contrôlé depuis l'interface Proxmox, où les deux nœuds et leurs machines virtuelles sont visibles.

<img width="1833" height="1090" alt="c5-validation" src="https://github.com/user-attachments/assets/880e1844-0c04-40ed-bb82-4135d05b789c" />


Le TP nous a permis de mettre en place une infrastructure Proxmox composée de deux hyperviseurs, d'un réseau de migration et d'un stockage SAN partagé utilisant iSCSI et LVM.

Cette configuration facilite la gestion centralisée des machines virtuelles et leur déplacement entre les hyperviseurs.

---

> Rapport partiellement reformulé à l'aide de ChatGPT.
