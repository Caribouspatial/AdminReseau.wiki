## Création de l'hyperviseur hyps0202

Configuration est identique à celles du TP1 sauf sont IP qui devient 172.31.80.102
on s'y connecte via le jump avec l'adresse https://172.31.80.102:8006

## création de la nouvelle VM

Dans les options de la futur VM Debian, il faut ajouter un disque dur basé sur le SAN SCSCI0 de 500Go et le sélectionner dans les options lors de l'installation. après l'installation. éteindre la VM et aller dans options et changer l'ordre d'amorçage, mettre le nouveau disque (SCSCI1 chez nous en première place), sinon la VM va reboot en priorité de l'os.

L'OS de la VM se lance.

