# TP DHCP

**École Supérieure Polytechnique (ESP) – Université Cheikh Anta Diop**
Licence 3 GLSI-A

Réalisé par : Ndèye Marième Ndoye

---

# TP DHCP : installation et configuration d’un serveur DHCP avec Kea

## Objectif et environnement

Ce TP consiste à installer un serveur DHCP (DHCPv4) avec Kea et à stocker les baux (les adresses attribuées aux clients) dans une base de données MariaDB.

Je disposais d’une machine virtuelle Ubuntu 24.04 sous VirtualBox. Les versions installées sont Kea 2.4.1 et MariaDB 10.11.14. Le serveur écoute sur l’interface `enp0s3` et distribue des adresses du réseau `192.168.10.0/24`.

## Partie 1 : installation des paquets

**Erreur nginx.** Au départ, `apt` était bloqué par une erreur de nginx, déjà présent sur la machine : un ancien site activé utilisait un certificat (`mondomaine.crt`) qui n’existe pas. J’ai supprimé le lien `/etc/nginx/sites-enabled/monsite`, puis terminé l’installation interrompue avec `sudo dpkg --configure -a` et mis à jour la liste des paquets avec `sudo apt update` (Figure 1).

![Figure 1 : Fin de l’installation de nginx et mise à jour des paquets](images/fig01.png)

*Figure 1 : Fin de l’installation de nginx et mise à jour des paquets*

**Installation.** J’ai ensuite installé Kea et MariaDB avec la commande `sudo apt install -y kea-dhcp4-server kea-admin mariadb-server` (Figure 2).

![Figure 2 : Installation de Kea et de MariaDB](images/fig02.png)

*Figure 2 : Installation de Kea et de MariaDB*

## Partie 2 : création de la base de données

Dans MariaDB (`sudo mysql`), j’ai créé la base `kea` avec la commande `CREATE DATABASE kea;` (Figure 3).

![Figure 3 : Création de la base kea](images/fig03.png)

*Figure 3 : Création de la base kea*

J’ai ensuite créé l’utilisateur `kea` avec un mot de passe, lui ai donné tous les droits sur la base `kea` avec `GRANT ALL ON kea.* TO 'kea'@'localhost';`, puis j’ai exécuté `FLUSH PRIVILEGES;` (Figure 4).

![Figure 4 : Création de l’utilisateur kea et attribution des droits](images/fig04.jpg)

*Figure 4 : Création de l’utilisateur kea et attribution des droits*

Les tables de Kea sont créées dans la base avec la commande `sudo kea-admin db-init mysql -u kea -p <mot de passe> -n kea`. La commande `db-version` confirme que le schéma est en version 19.0 (Figure 5).

![Figure 5 : Initialisation de la base avec kea-admin](images/fig05.png)

*Figure 5 : Initialisation de la base avec kea-admin*

## Partie 3 : configuration de MariaDB

Dans le fichier `/etc/mysql/mariadb.conf.d/50-server.cnf`, j’ai mis la ligne `bind-address = 0.0.0.0` pour que MariaDB écoute sur toutes les interfaces (Figure 6).

![Figure 6 : Ligne bind-address dans 50-server.cnf](images/fig06.png)

*Figure 6 : Ligne bind-address dans 50-server.cnf*

J’ai redémarré MariaDB avec `sudo systemctl restart mariadb`. La commande `sudo ss -ltn | grep 3306` montre que le port 3306 écoute sur `0.0.0.0` (Figure 7).

![Figure 7 : MariaDB en écoute sur le port 3306](images/fig07.png)

*Figure 7 : MariaDB en écoute sur le port 3306*

## Partie 4 : configuration de Kea

J’ai sauvegardé l’ancien fichier avec `sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.old`, puis j’ai écrit la configuration dans `/etc/kea/kea-dhcp4.conf` :

```json
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": ["enp0s3"] },
    "lease-database": {
      "type": "mysql", "name": "kea", "user": "kea",
      "password": "<mot de passe>", "host": "127.0.0.1", "port": 3306
    },
    "valid-lifetime": 3600, "renew-timer": 900, "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [{
      "id": 1,
      "subnet": "192.168.10.0/24",
      "pools": [{ "pool": "192.168.10.100 - 192.168.10.200" }],
      "option-data": [
        { "name": "routers", "data": "192.168.10.1" },
        { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
        { "name": "domain-name", "data": "glsi.local" }
      ]
    }]
  }
}
```

**Bibliothèque MySQL.** Le sujet prévoyait un bloc `hooks-libraries` avec la bibliothèque `libdhcp_mysql.so`. Cette bibliothèque n’existe pas dans la version de Kea installée et empêchait la configuration de se charger. Je l’ai supprimée : la section `lease-database` suffit pour utiliser MariaDB.

**Droits et test.** Le fichier contient le mot de passe de la base, donc j’ai restreint ses droits avec `sudo chown root:_kea /etc/kea/kea-dhcp4.conf` et `sudo chmod 640 /etc/kea/kea-dhcp4.conf`. Le test `sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf` charge le sous-réseau `192.168.10.0/24` et indique que Kea écoute sur `enp0s3` (Figure 8).

![Figure 8 : Test de la configuration de Kea](images/fig08.png)

*Figure 8 : Test de la configuration de Kea*

## Partie 5 : démarrage et vérification

J’ai activé et démarré le service avec `sudo systemctl enable kea-dhcp4-server` et `sudo systemctl restart kea-dhcp4-server`.

**Erreur d’accès à la base.** Au premier démarrage, le journal (`sudo journalctl -u kea-dhcp4-server`) affichait l’erreur `Access denied for user 'kea'@'localhost'`. Le mot de passe du fichier de configuration était différent de celui de l’utilisateur `kea` dans MariaDB. J’ai corrigé le mot de passe dans `kea-dhcp4.conf`, puis redémarré le service. La commande `systemctl is-active kea-dhcp4-server` renvoie `active`, et le journal affiche `opening MySQL lease database` puis `DHCP4_STARTED` (Figure 9, où les lignes d’erreur visibles datent de l’ancien mot de passe).

![Figure 9 : Démarrage du service Kea et journal](images/fig09.png)

*Figure 9 : Démarrage du service Kea et journal*

Enfin, j’ai interrogé la table des baux avec `sudo mysql kea -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, hostname, expire FROM lease4;"`. La requête s’exécute sans erreur. Elle ne renvoie aucune ligne, car aucun client DHCP n’a encore demandé d’adresse (Figure 10).

![Figure 10 : Requête sur la table lease4](images/fig10.png)

*Figure 10 : Requête sur la table lease4*

## Conclusion

J’ai installé Kea et MariaDB, créé la base `kea` et configuré le serveur DHCP pour le réseau `192.168.10.0/24` avec stockage des baux dans MariaDB. Le service est actif et connecté à la base. Ce TP montre qu’un serveur DHCP peut enregistrer ses baux dans une base de données : dès qu’un client sera connecté en DHCP sur le même réseau, son bail apparaîtra dans la table `lease4`.
