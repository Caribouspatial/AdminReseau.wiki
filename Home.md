
Welcome to the AdminReseau wiki!

## Groupe 2:

Aerts Justin

Valcke Tristan

# Diagrammes

<img width="901" height="709" alt="Sans titre" src="https://github.com/user-attachments/assets/940ad18d-262c-42a3-b562-665fe8e34570" />

# Setup

| Élément | Formule | Votre valeur |
|---------|---------|--------------|
| VLAN ID pour les VM | `GID0` | `20` |
| IP WAN de pfSense | `172.31.80.2/24` | `172.31.90.2/24` |
| Passerelle / DNS WAN | fixe | `172.31.90.254` |
| IP LAN (= MGM) de pfSense | `172.31.80.2GID/24` | `172.31.80.202/24` |
| IP de gestion de l'hyperviseur `hyps<GID>01` | `172.31.80.2/24` | À compléter |
| Passerelle / DNS de gestion | fixe | `172.31.80.254` |
| FQDN de l'hyperviseur | `hypsGID01.lab.ephec-ti.be` | `hyps0201.lab.ephec-ti.be` |
| IP VMNet de pfSense (OPT2 / VLAN) | `10.GID.0.254/24` | `10.2.0.1/24` |
| Sous-réseau VMNet | `10.GID.0.0/24` | `10.2.0.0/24` |
| Plage DHCP sur VMNet | `10.GID.0.50 – 10.GID.0.100` | `10.2.0.100 – 10.2.0.200` |

À compléter

**`fwns0201`**

| Périphérique | Bridge | MAC | Interface pfSense |
|--------------|--------|-----|-------------------|
| net0 | stuWan | À compléter | WAN (`vtnet0`) |
| net1 | stuMgm | À compléter | LAN (`vtnet1`) |
| net2 | stuVmNet | À compléter | OPT1 (`vtnet2`) |

**Remarque :** Un VLAN 20 a été créé sur `vtnet2` (OPT1). La nouvelle interface OPT2 a été renommée **VMNet** et configurée avec l'adresse `10.2.0.1/24`.

**`hyps0201`**

| Périphérique | Bridge | MAC | Rôle |
|--------------|--------|-----|------|
| net0 | stuMgm | À compléter | Gestion (`vmbr0`) |
| net1 | stuVmNet | À compléter | Réseau des VM (port du bridge `vmnets`) |
| net2 | stuMig | À compléter | Migration (prochain labo) |
| net3 | stuSan | À compléter | SAN (prochain labo) |
