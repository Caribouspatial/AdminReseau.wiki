Aerts Justin 
Valcke Tristan

Creez une VM avec l'os debian utilisé précédement

Dans le terminal passer en root et donner les droit sudo à l'utilisateur minimal, retourner sur cet utilisateur (user123 ici)
et taper cette commande:

sudo apt install acl ca-certificates curl fping git lsb-release mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-command-runner python3-dotenv python3-pip python3-psutil python3-pymysql python3-redis python3-setuptools python3-systemd rrdtool snmp snmpd unzip wget whois

ajouter un user librenms:

sudo useradd librenms -d /opt/librenms -M -r -s "$(which bash)"

cloner le git librenms:

cd /opt
git clone https://github.com/librenms/librenms.git

Donner les permission à librenms:



