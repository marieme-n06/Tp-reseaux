<p align="center"><img src="captures/logo-ucad.png" alt="Logo UCAD" width="120"></p>

<h3 align="center">Université Cheikh Anta Diop de Dakar (UCAD)</h3>
<h3 align="center">École Supérieure Polytechnique (ESP)</h3>

<h1 align="center">Compte rendu de TP : Service DNS avec BIND9 en binôme</h1>
<p align="center">Partie 2 : cache récursif, zones directe et inverse, Kea, serveur secondaire et sécurisation</p>

<p align="center"><b>Domaine :</b> groupe10.lab &nbsp;|&nbsp; <b>Réseau :</b> 192.168.10.0/24</p>

<p align="center"><b>Réalisé par :</b><br>Adja Soukeye Faye<br>Ndèye Marième Ndoye</p>

<p align="center"><b>Classe :</b> L3-GLSI-A<br><b>Module :</b> Services Réseaux Avancés<br><b>Enseignant :</b> Dr Keba Gueye</p>

<p align="center">Année universitaire 2026-2027 &nbsp;|&nbsp; 16 décembre 2026</p>

---

## Sommaire

- [1. Objectif du TP](#1-objectif-du-tp)
- [2. Environnement et répartition](#2-environnement-et-répartition)
- [3. Réseau commun avec ZeroTier](#3-réseau-commun-avec-zerotier)
- [4. Étape 1 : cache récursif sur ns1](#4-étape-1--cache-récursif-sur-ns1)
- [5. Étape 2 : zone directe groupe10.lab](#5-étape-2--zone-directe-groupe10lab)
- [6. Étape 3 : zone inverse](#6-étape-3--zone-inverse)
- [7. Étape 4 : intégration Kea](#7-étape-4--intégration-kea)
- [8. Étape 5 : serveur secondaire ns2](#8-étape-5--serveur-secondaire-ns2)
- [9. Étape 6 : sécurisation](#9-étape-6--sécurisation)
- [10. Difficultés rencontrées](#10-difficultés-rencontrées)
- [11. Conclusion](#11-conclusion)


## 1. Objectif du TP

Mettre en place, à deux et à distance, un service DNS complet pour le domaine `groupe10.lab` (réseau `192.168.10.0/24`) : un cache récursif, une zone directe, une zone inverse, la distribution des paramètres DNS par DHCP (Kea), un serveur secondaire, puis la sécurisation du service.

Le prof n'a pas attribué de numéro de groupe : nous avons choisi X = 10.


## 2. Environnement et répartition


### 2.1 Machines, adresses et responsables

Nous avons utilisé trois machines virtuelles (VirtualBox) pour les cinq rôles de l'énoncé. Chaque rôle garde sa propre adresse IP : les tests se passent comme avec cinq machines séparées.

| Rôle | Adresse IP | Machine virtuelle | Système | Responsable |
|---|---|---|---|---|
| ns1 (DNS primaire) | 192.168.10.10 | VM d'Adja | Kali Linux (BIND 9.20) | Adja |
| client1 | reçue de Kea (192.168.10.100) | 2e VM d'Adja | Ubuntu 24.04 | Adja |
| ns2 (DNS secondaire) | 192.168.10.11 | VM de Marième | Ubuntu 24.04 | Marième |
| dhcp (Kea) | 192.168.10.5 | VM de Marième | Ubuntu 24.04 | Marième |
| srv-web (SSH + noVNC) | 192.168.10.20 | VM de Marième | Ubuntu 24.04 | Marième |


### 2.2 Valeurs utilisées

| Élément | Valeur |
|---|---|
| Domaine (zone directe) | groupe10.lab |
| Zone inverse | 10.168.192.in-addr.arpa |
| Réseau commun | ZeroTier, sous-réseau 192.168.10.0/24, attribution automatique désactivée |
| Carte ZeroTier (toutes les VM) | ztcdcnavmz |
| Redirecteurs DNS | 8.8.8.8 et 1.1.1.1 |
| Plage DHCP (Kea) | 192.168.10.100 à 192.168.10.150 |
| Clé TSIG | tsig-groupe10 (hmac-sha256) |
| Adresse de la VM d'Adja sur la box (tests hors LAN) | 192.168.1.184 |


### 2.3 Partage du travail

| Étape | Adja | Marième |
|---|---|---|
| Réseau ZeroTier | Création du réseau, autorisations, adresses | Connexion de sa VM au réseau |
| 1. Cache récursif | Configuration et tests sur ns1 | Installation de BIND9 |
| 2. Zone directe | Zone sur ns1, tests, connexion SSH/noVNC par nom | Préparation de srv-web (SSH, noVNC) |
| 3. Zone inverse | Zone sur ns1, tests | Vérification depuis sa VM |
| 4. Kea | Tests sur client1 | Configuration de Kea |
| 5. Secondaire | Transfert et notification sur ns1, tests | Configuration de ns2 |
| 6. Sécurisation | Clé TSIG, version, pare-feu et journaux de ns1 | Clé TSIG, version et pare-feu de sa VM |


## 3. Réseau commun avec ZeroTier

**But :** Relier les VM des deux PC, situés dans deux maisons, dans un même réseau 192.168.10.0/24. ZeroTier crée un réseau Ethernet virtuel (niveau 2) qui transporte aussi le broadcast, indispensable au DHCP.

Configuration du réseau sur le site ZeroTier : réseau privé, sous-réseau `192.168.10.0/24`, attribution automatique d'adresses désactivée, adresses fixes données à la main à chaque serveur. client1 ne reçoit aucune adresse de ZeroTier : c'est Kea qui la lui donne.

```
curl -s https://install.zerotier.com | sudo bash
sudo zerotier-cli join <ID du réseau>
```

Chaque VM installe ZeroTier puis demande à rejoindre le réseau. La réponse `200 join OK` signifie que la demande est envoyée ; Adja l'accepte ensuite sur le site ZeroTier.

![Figure 1](captures/figure-01.png)

*Figure 1 : VM d'Adja : demande d'entrée dans le réseau ZeroTier (ID masqué)*

![Figure 2](captures/figure-02.png)

*Figure 2 : VM de Marième : demande d'entrée dans le même réseau (ID masqué)*

Une fois la VM autorisée, la carte ZeroTier `ztcdcnavmz` reçoit ses adresses fixes. Vérification :

```
ip -br a
```

![Figure 3](captures/figure-03.png)

*Figure 3 : Carte ZeroTier de la VM d'Adja*

Au moment de cette capture, l'adresse 192.168.10.5 (dhcp) était encore sur la VM d'Adja. Pour équilibrer le travail, le rôle dhcp a ensuite été déplacé sur la VM de Marième : la VM d'Adja garde seulement 192.168.10.10.

Même vérification sur la VM de Marième :

![Figure 4](captures/figure-04.png)

*Figure 4 : Carte ZeroTier de la VM de Marième : 192.168.10.11 (ns2) et 192.168.10.20 (srv-web)*

L'adresse 192.168.10.5 a été ajoutée ensuite à cette carte, quand Kea a été installé chez Marième (voir la partie 10).

Test de communication entre les deux PC, de ns1 vers ns2 :

```
ping -c 4 192.168.10.11
```

![Figure 5](captures/figure-05.png)

*Figure 5 : Ping de la VM d'Adja vers ns2 (192.168.10.11), à travers Internet*

`ttl=64` : aucun routeur traversé, les deux VM sont dans le même réseau virtuel. Les temps de 17 à 777 ms viennent du passage par Internet.

Chaque VM prend le nom de son rôle principal, pour que l'invite indique la machine utilisée. La ligne `127.0.1.1` de `/etc/hosts` est corrigée avec le nouveau nom :

```
sudo hostnamectl set-hostname ns1
sudo nano /etc/hosts
```

![Figure 6](captures/figure-06.png)

*Figure 6 : Renommage de la VM d'Adja en ns1*

![Figure 7](captures/figure-07.png)

*Figure 7 : Renommage de la VM de Marième en ns2*


## 4. Étape 1 : cache récursif sur ns1

**But :** Faire de ns1 un résolveur avec cache : ns1 transmet les noms extérieurs à des redirecteurs, garde les réponses en mémoire, et ne répond qu'aux machines du réseau du TP (ACL).

Le fichier d'options du premier TP est sauvegardé, vidé, puis réécrit :

```
sudo cp /etc/bind/named.conf.options /etc/bind/named.conf.options.tp-glsi
sudo truncate -s 0 /etc/bind/named.conf.options
sudo nano /etc/bind/named.conf.options
```

![Figure 8](captures/figure-08.png)

*Figure 8 : Sauvegarde puis réécriture du fichier des options*

Contenu écrit dans le fichier :

![Figure 9](captures/figure-09.png)

*Figure 9 : Fichier /etc/bind/named.conf.options de ns1*

| Directive | Rôle |
|---|---|
| acl "lan" | Liste des machines autorisées : ns1 elle-même et 192.168.10.0/24 |
| listen-on | ns1 écoute seulement sur 127.0.0.1 et 192.168.10.10 |
| allow-query { lan; } | Seul le LAN peut interroger ns1 |
| recursion yes / allow-recursion { lan; } | ns1 résout les noms extérieurs, seulement pour le LAN |
| forwarders / forward only | Les noms extérieurs passent toujours par 8.8.8.8 ou 1.1.1.1 |
| dnssec-validation auto | Vérifie les signatures DNSSEC des réponses |

Limiter la récursion au LAN empêche l'utilisation de ns1 dans une attaque par amplification DNS.

Vérification de la syntaxe, redémarrage de BIND et contrôle de son état :

```
sudo named-checkconf
sudo systemctl restart named
sudo systemctl status named --no-pager
```

![Figure 10](captures/figure-10.png)

*Figure 10 : Vérification de la syntaxe et redémarrage : service actif*

`named-checkconf` n'affiche rien : la syntaxe est correcte. Le service est `active (running)`.

Test du cache : la même requête est envoyée deux fois à ns1.

```
dig @192.168.10.10 www.ucad.sn
```

![Figure 11](captures/figure-11.png)

*Figure 11 : Première requête vers www.ucad.sn : 592 ms*

![Figure 12](captures/figure-12.png)

*Figure 12 : Même requête une seconde fois : 12 ms*

La deuxième réponse vient du cache de ns1 : le temps passe de 592 ms à 12 ms, et le TTL a baissé (86400 puis 86393).

Test de l'ACL : l'option `-b` envoie la question depuis l'adresse de la VM sur la box (192.168.1.184), qui n'est pas dans la liste `lan` :

```
dig @192.168.10.10 -b 192.168.1.184 www.ucad.sn
```

![Figure 13](captures/figure-13.png)

*Figure 13 : Requête envoyée depuis une adresse hors LAN (192.168.1.184) : REFUSED*

`status: REFUSED` et `EDE: 18 (Prohibited)` : l'ACL bloque la machine extérieure au réseau du TP.


## 5. Étape 2 : zone directe groupe10.lab

**But :** Rendre ns1 responsable du domaine groupe10.lab, avec les enregistrements SOA, NS, A, CNAME, MX et TXT, puis se connecter à srv-web par son nom.


### 5.1 Déclaration de la zone

Le fichier des zones est vidé, puis la zone y est déclarée :

```
sudo nano /etc/bind/named.conf.local
sudo cat /etc/bind/named.conf.local
```

![Figure 14](captures/figure-14.png)

*Figure 14 : Déclaration de la zone dans /etc/bind/named.conf.local*

`type primary` : ns1 détient l'original de la zone. Les anciennes zones du TP précédent (glsi.local) ont été retirées.


### 5.2 Fichier de zone

Les fichiers de zone sont rangés dans un dossier à part :

```
sudo mkdir -p /etc/bind/zones
sudo nano /etc/bind/zones/db.groupe10.lab
```

![Figure 15](captures/figure-15.png)

*Figure 15 : Création du dossier des zones et du fichier de zone*

Contenu du fichier `/etc/bind/zones/db.groupe10.lab` (version initiale, serial 2026121601) :

```
$TTL 86400
@   IN  SOA ns1.groupe10.lab. admin.groupe10.lab. (
        2026121601  ; Serial (AAAAMMJJnn)
        3600        ; Refresh
        900         ; Retry
        604800      ; Expire
        86400 )     ; Negative cache TTL
@   IN  NS  ns1.groupe10.lab.
@   IN  NS  ns2.groupe10.lab.
@   IN  MX  10 srv-web.groupe10.lab.
@   IN  TXT "TP DNS groupe10 - Adja et Marieme"
ns1      IN  A   192.168.10.10
ns2      IN  A   192.168.10.11
dhcp     IN  A   192.168.10.5
srv-web  IN  A   192.168.10.20
ssh      IN  CNAME  srv-web
novnc    IN  CNAME  srv-web
```

| Enregistrement | Rôle |
|---|---|
| SOA | Identité de la zone ; le serial est augmenté à chaque modification |
| NS | Serveurs responsables de la zone : ns1 et ns2 |
| A | Nom vers adresse IPv4, une ligne par machine fixe |
| CNAME | Alias : ssh et novnc pointent vers srv-web |
| MX | Serveur de messagerie (priorité 10) ; il pointe vers un nom qui a un A, jamais vers un CNAME |
| TXT | Texte libre identifiant le groupe |

Vérification du fichier de zone, puis de toute la configuration, et redémarrage :

```
sudo named-checkzone groupe10.lab /etc/bind/zones/db.groupe10.lab
sudo named-checkconf -z
sudo systemctl restart named
```

![Figure 16](captures/figure-16.png)

*Figure 16 : Fichier de zone valide (named-checkzone OK)*

`loaded serial 2026121601` puis `OK` : le fichier est valide et la zone est chargée.


### 5.3 Tests avec dig

Chaque type d'enregistrement est interrogé avec `dig`, directement sur ns1 :

```
dig @192.168.10.10 srv-web.groupe10.lab
```

![Figure 17](captures/figure-17.png)

*Figure 17 : Enregistrement A de srv-web, avec le drapeau aa*

```
dig @192.168.10.10 ssh.groupe10.lab
```

![Figure 18](captures/figure-18.png)

*Figure 18 : Alias ssh : CNAME vers srv-web, puis son adresse*

ns1 renvoie l'alias puis l'adresse finale de srv-web, en une seule réponse.

```
dig @192.168.10.10 groupe10.lab MX
```

![Figure 19](captures/figure-19.png)

*Figure 19 : Enregistrement MX, avec l'adresse de srv-web en section ADDITIONAL*

```
dig @192.168.10.10 groupe10.lab TXT +short
dig @192.168.10.10 groupe10.lab NS +short
```

![Figure 20](captures/figure-20.png)

*Figure 20 : Enregistrements TXT et NS*

Le drapeau `aa` (Authoritative Answer) prouve que ns1 fait autorité sur la zone.


### 5.4 Connexion par nom en SSH et noVNC

Le test se fait depuis la VM d'Adja vers srv-web (VM de Marième) : la connexion traverse ZeroTier. La VM d'Adja utilise ns1 comme serveur DNS (fichier `/etc/resolv.conf`, réglage temporaire) :

```
nameserver 192.168.10.10
search groupe10.lab
```

![Figure 21](captures/figure-21.png)

*Figure 21 : DNS de la VM d'Adja pointé vers ns1, puis résolution de ssh.groupe10.lab*

Sur la capture, la ligne `search` contient une faute de frappe (`group10.lab`), corrigée ensuite en `groupe10.lab`. Le test `getent` utilise le nom complet `ssh.groupe10.lab` : il n'est pas concerné par cette ligne.

Sur srv-web (VM de Marième), le serveur SSH est activé et le nom du compte est vérifié :

```
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
whoami
```

![Figure 22](captures/figure-22.png)

*Figure 22 : Sur srv-web : serveur SSH actif*

![Figure 23](captures/figure-23.png)

*Figure 23 : Sur srv-web : nom du compte utilisé pour la connexion*

Depuis la VM d'Adja, connexion SSH en utilisant le nom de l'alias :

```
ssh marieme@ssh.groupe10.lab
```

![Figure 24](captures/figure-24.png)

*Figure 24 : Connexion SSH par nom : ssh.groupe10.lab est traduit en 192.168.10.20*

L'invite devient `marieme@ns2` : la connexion est ouverte sur la VM de Marième, à travers ZeroTier.

Pour noVNC, un tunnel SSH relie le port 6080 de la VM d'Adja au port 6080 de srv-web :

```
ssh -L 6080:localhost:6080 marieme@novnc.groupe10.lab
```

![Figure 25](captures/figure-25.png)

*Figure 25 : Tunnel SSH vers novnc.groupe10.lab (port 6080)*

Puis, dans Firefox sur la VM d'Adja : `http://localhost:6080/vnc.html`.

![Figure 26](captures/figure-26.png)

*Figure 26 : Bureau de srv-web affiché dans noVNC, via le tunnel*


## 6. Étape 3 : zone inverse

**But :** Permettre de retrouver le nom d'une machine à partir de son adresse IP (enregistrements PTR).

Nom de la zone : les trois premiers octets du réseau à l'envers, suivis de `.in-addr.arpa`, soit `10.168.192.in-addr.arpa`.

La zone inverse est ajoutée dans `/etc/bind/named.conf.local`, à la suite de la zone directe :

![Figure 27](captures/figure-27.png)

*Figure 27 : Déclaration des deux zones dans named.conf.local*

Le fichier de zone inverse est créé :

```
sudo nano /etc/bind/zones/db.192.168.10
```

![Figure 28](captures/figure-28.png)

*Figure 28 : Fichier de zone inverse /etc/bind/zones/db.192.168.10*

Dans un PTR, seul le dernier octet est écrit (20 = 192.168.10.20), et le nom complet se termine par un point.

Vérification et redémarrage :

```
sudo named-checkzone 10.168.192.in-addr.arpa /etc/bind/zones/db.192.168.10
sudo named-checkconf -z
sudo systemctl restart named
```

![Figure 29](captures/figure-29.png)

*Figure 29 : Zone inverse valide, les deux zones chargées*

Recherche inverse : `-x` demande le nom associé à une adresse.

```
dig @192.168.10.10 -x 192.168.10.20
```

![Figure 30](captures/figure-30.png)

*Figure 30 : dig -x 192.168.10.20 : srv-web.groupe10.lab, avec le drapeau aa*

Une petite boucle vérifie les autres adresses fixes :

```
for ip in 10 11 5; do dig @192.168.10.10 -x 192.168.10.$ip +short; done
```

![Figure 31](captures/figure-31.png)

*Figure 31 : PTR de ns1, ns2 et dhcp*

Même vérification depuis la VM de Marième, à travers ZeroTier :

```
dig @192.168.10.10 -x 192.168.10.11
dig @192.168.10.10 -x 192.168.10.5 +short
```

![Figure 32](captures/figure-32.png)

*Figure 32 : Vérification depuis la VM de Marième : ses adresses ont bien leur nom*


## 7. Étape 4 : intégration Kea

**But :** Distribuer à client1, par DHCP, son adresse IP, les serveurs DNS (ns1 et ns2) et le nom de domaine, pour qu'il puisse utiliser les noms courts.

Configuration de Kea sur la VM de Marième, partie utile de `/etc/kea/kea-dhcp4.conf` :

```
"interfaces": [ "ztcdcnavmz/192.168.10.5" ]
"subnet": "192.168.10.0/24"
"pools": [ { "pool": "192.168.10.100 - 192.168.10.150" } ]
"option-data": [
  { "name": "domain-name-servers", "data": "192.168.10.10, 192.168.10.11" },
  { "name": "domain-name",  "data": "groupe10.lab" },
  { "name": "domain-search", "data": "groupe10.lab" } ]
```

![Figure 33](captures/figure-33.png)

*Figure 33 : Fichier de configuration de Kea*

La capture a été prise avant de remplacer `ztXXXXXXXX` par le nom réel de la carte. Le test de la figure suivante confirme que Kea écoute bien sur `ztcdcnavmz`, adresse 192.168.10.5.

| Paramètre | Rôle |
|---|---|
| interfaces …/192.168.10.5 | Kea écoute sur la carte ZeroTier et répond avec l'adresse du rôle dhcp |
| pools | Adresses distribuées ; les serveurs (.5, .10, .11, .20) sont en dehors |
| domain-name-servers (option 6) | Serveurs DNS donnés aux clients : ns1 puis ns2 |
| domain-name (15) / domain-search (119) | Domaine du client et domaine ajouté aux noms courts |
| pas d'option routers | Le réseau ZeroTier n'a pas de passerelle ; client1 garde sa carte NAT pour Internet |

Vérification de la syntaxe, puis redémarrage de Kea :

```
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
sudo systemctl status kea-dhcp4-server --no-pager
```

![Figure 34](captures/figure-34.png)

*Figure 34 : Syntaxe valide (Kea écoute sur 192.168.10.5, interface ztcdcnavmz) et service actif*

Sur client1, demande d'une adresse sur la carte ZeroTier :

```
sudo dhclient -v ztcdcnavmz
```

![Figure 35](captures/figure-35.png)

*Figure 35 : Sur client1 : cycle DORA, adresse 192.168.10.100 reçue de 192.168.10.5*

Les quatre messages du cycle DORA apparaissent : DISCOVER, OFFER, REQUEST, ACK. `from 192.168.10.5` montre que c'est bien Kea qui répond.

Vérification des paramètres DNS reçus, puis test d'un nom court :

```
resolvectl status ztcdcnavmz
ping -c 2 srv-web
```

![Figure 36](captures/figure-36.png)

*Figure 36 : Sur client1 : serveurs DNS et domaine reçus, ping du nom court srv-web*

Sous Ubuntu, `/etc/resolv.conf` pointe vers le résolveur local `127.0.0.53` ; les serveurs DNS reçus par DHCP sont visibles avec `resolvectl status`.


## 8. Étape 5 : serveur secondaire ns2

**But :** Faire de ns2 une copie de ns1 : ns2 recopie les zones (transfert), est prévenu de chaque modification (notify), et continue de répondre si ns1 tombe en panne.


### 8.1 Sur ns1 : autoriser le transfert et prévenir ns2

```
zone "groupe10.lab" {
    type primary;
    file "/etc/bind/zones/db.groupe10.lab";
    allow-transfer { 192.168.10.11; };
    also-notify { 192.168.10.11; };
    notify yes;
};
(même ajout pour la zone 10.168.192.in-addr.arpa)
```

```
sudo named-checkconf -z && sudo systemctl restart named
```

![Figure 37](captures/figure-37.png)

*Figure 37 : Configuration de ns1 valide après l'ajout du transfert*


### 8.2 Sur ns2 : options et zones secondaires

Le fichier d'options de ns2 est sauvegardé, vidé, puis réécrit :

![Figure 38](captures/figure-38.png)

*Figure 38 : Sur ns2 : sauvegarde puis réécriture du fichier des options*

![Figure 39](captures/figure-39.png)

*Figure 39 : Options de ns2 : identiques à ns1, sauf listen-on (192.168.10.11)*

Le fichier des zones de ns2 est vidé, puis les zones secondaires y sont déclarées :

```
sudo cp /etc/bind/named.conf.local /etc/bind/named.conf.local.origine
sudo truncate -s 0 /etc/bind/named.conf.local
sudo nano /etc/bind/named.conf.local
```

![Figure 40](captures/figure-40.png)

*Figure 40 : Zones secondaires de ns2 : copie depuis ns1 (192.168.10.10)*

ns2 n'a aucun fichier de zone à écrire : il enregistre les copies reçues dans `/var/cache/bind`.


### 8.3 Propagation d'une modification

Sur ns1, un alias `www` est ajouté et le serial passe de `2026121601` à `2026121602` :

```
sudo nano /etc/bind/zones/db.groupe10.lab
```

![Figure 41](captures/figure-41.png)

*Figure 41 : Sur ns1 : ajout de l'alias www et serial passé à 2026121602*

La zone est vérifiée puis rechargée, sans redémarrer BIND ; ns1 envoie alors un notify à ns2 :

```
sudo named-checkzone groupe10.lab /etc/bind/zones/db.groupe10.lab && sudo rndc reload groupe10.lab
```

![Figure 42](captures/figure-42.png)

*Figure 42 : Sur ns1 : vérification et rechargement de la zone*

ns2 est interrogé directement :

```
dig @192.168.10.11 www.groupe10.lab +short
dig @192.168.10.11 groupe10.lab SOA +short
```

![Figure 43](captures/figure-43.png)

*Figure 43 : Interrogation de ns2 : www existe et le serial est 2026121602*

La modification faite sur ns1 est arrivée seule sur ns2. Sans augmentation du serial, ns2 ne l'aurait pas recopiée.


### 8.4 Tentative de transfert depuis client1

```
dig @192.168.10.10 groupe10.lab AXFR
```

![Figure 44](captures/figure-44.png)

*Figure 44 : Sur client1 : transfert de zone refusé (Transfer failed)*

client1 n'est pas autorisé par `allow-transfer` : il ne peut pas copier la zone.


### 8.5 Arrêt de ns1

```
sudo systemctl stop named          # sur ns1
dig srv-web.groupe10.lab           # sur client1
resolvectl status ztcdcnavmz       # sur client1
```

![Figure 45](captures/figure-45.png)

*Figure 45 : ns1 arrêté : client1 obtient toujours la réponse, et le serveur DNS en cours est 192.168.10.11 (ns2)*

Avant le test, le cache de client1 a été vidé (`resolvectl flush-caches`) : le TTL complet (86400) montre que la réponse vient bien d'un serveur. Le temps de 979 ms correspond à l'essai vers ns1, arrêté, avant le passage à ns2. ns1 est ensuite relancé (`sudo systemctl start named`).


## 9. Étape 6 : sécurisation

**But :** Protéger le service DNS : signer les transferts de zone (TSIG), masquer la version de BIND, filtrer le port 53 avec un pare-feu, et lire les journaux.


### 9.1 Clé TSIG pour les transferts

ns1 et ns2 partagent une clé secrète `tsig-groupe10`. Sans la clé, une machine qui usurperait l'adresse de ns2 ne peut plus copier la zone. La clé est générée sur ns1 (`tsig-keygen -a hmac-sha256 tsig-groupe10`), copiée en privé sur ns2, et n'apparaît sur aucune capture.

```
sudo chown root:bind /etc/bind/tsig-groupe10.key
sudo chmod 640 /etc/bind/tsig-groupe10.key
```

![Figure 46](captures/figure-46.png)

*Figure 46 : Sur ns1 : droits du fichier de la clé (lisible seulement par root et le groupe bind)*

Fichier `/etc/bind/named.conf.local` de ns1 :

```
include "/etc/bind/tsig-groupe10.key";
server 192.168.10.11 { keys { tsig-groupe10; }; };

zone "groupe10.lab" {
    type primary;
    file "/etc/bind/zones/db.groupe10.lab";
    allow-transfer { key tsig-groupe10; };
    also-notify { 192.168.10.11; };
    notify yes;
};
(même configuration pour la zone 10.168.192.in-addr.arpa)
```

```
sudo named-checkconf -z && sudo systemctl restart named
```

![Figure 47](captures/figure-47.png)

*Figure 47 : Sur ns1 : configuration valide avec la clé*

Sur ns2, le même fichier de clé est créé, inclus, et les échanges avec ns1 sont signés :

![Figure 48](captures/figure-48.png)

*Figure 48 : Sur ns2 : inclusion de la clé et signature des échanges avec ns1*

Sur ns2, un nouveau transfert est forcé, puis le journal est lu :

```
sudo rndc retransfer groupe10.lab
sudo journalctl -u named -n 20 --no-pager | grep -i -E "transfer|tsig"
```

![Figure 49](captures/figure-49.png)

*Figure 49 : Sur ns2 : transfert forcé et signé par la clé tsig-groupe10*

Le journal montre `TSIG 'tsig-groupe10'` et `Transfer completed` (serial 2026121602) : le transfert est signé.

![Figure 50](captures/figure-50.png)

*Figure 50 : Sur ns2 : transfert demandé sans la clé, refusé*

![Figure 51](captures/figure-51.png)

*Figure 51 : Sur ns2 : transfert demandé avec la clé, réussi (signature masquée)*

Même depuis l'adresse de ns2, le transfert est refusé sans la clé. Avec la clé (`-k`), la zone complète est transmise en TCP, et la réponse est signée (ligne `TSIG hmac-sha256`).


### 9.2 Masquer la version de BIND

N'importe qui du LAN peut demander la version du serveur :

```
dig @192.168.10.10 version.bind TXT CH +short
```

![Figure 52](captures/figure-52.png)

*Figure 52 : ns1 avant : la version exacte de BIND est visible*

Trois lignes sont ajoutées dans le bloc `options` de `/etc/bind/named.conf.options` :

```
version "Masquee";
hostname none;
server-id none;
```

![Figure 53](captures/figure-53.png)

*Figure 53 : Ajout de version, hostname et server-id dans le bloc options de ns1*

La configuration est relue sans redémarrer, puis la version est redemandée :

```
sudo named-checkconf && sudo rndc reconfig
dig @192.168.10.10 version.bind TXT CH +short
```

![Figure 54](captures/figure-54.png)

*Figure 54 : ns1 après : la version renvoyée est « Masquee »*

Masquer la version ne corrige aucune faille, mais ne donne pas d'indice aux attaquants.

Même opération sur ns2 :

![Figure 55](captures/figure-55.png)

*Figure 55 : ns2 avant : la version exacte de BIND est visible*

![Figure 56](captures/figure-56.png)

*Figure 56 : Fichier des options de ns2 avec les trois lignes ajoutées*

![Figure 57](captures/figure-57.png)

*Figure 57 : ns2 après : version « Masquee », et ns2 répond toujours normalement*


### 9.3 Filtrer le port 53 avec ufw

Le DNS utilise le port 53 en UDP (requêtes) et en TCP (transferts, grosses réponses). Il est autorisé seulement depuis le réseau du TP.

```
# ns1 (VM d'Adja)
sudo ufw allow from 192.168.10.0/24 to any port 53 proto udp
sudo ufw allow from 192.168.10.0/24 to any port 53 proto tcp
sudo ufw allow 9993/udp          # ZeroTier
sudo ufw logging on
sudo ufw --force enable
```

Liste des règles actives sur ns1 :

```
sudo ufw status numbered
```

![Figure 58](captures/figure-58.png)

*Figure 58 : ns1 : pare-feu actif, port 53 ouvert seulement au réseau du TP*

Sur la VM de Marième, les règles ajoutées incluent aussi SSH et le DHCP :

```
sudo ufw allow 22/tcp
sudo ufw allow from 192.168.10.0/24 to any port 53 proto udp
sudo ufw allow from 192.168.10.0/24 to any port 53 proto tcp
sudo ufw allow in on ztcdcnavmz to any port 67 proto udp
sudo ufw allow 9993/udp
sudo ufw logging on
```

![Figure 59](captures/figure-59.png)

*Figure 59 : VM de Marième : règles ajoutées (SSH, DNS, DHCP sur ZeroTier, ZeroTier)*

```
sudo ufw --force enable
sudo ufw status numbered
```

![Figure 60](captures/figure-60.png)

*Figure 60 : VM de Marième : pare-feu actif et liste des règles*

Sur la VM de Marième, le port 22 (SSH de srv-web) et le port 67/udp sur la carte ZeroTier (Kea) sont aussi ouverts. La règle « Nginx Full » existait déjà avant ce TP.

Vérification que Kea répond toujours, pare-feu actif :

```
sudo dhclient -v ztcdcnavmz
```

![Figure 61](captures/figure-61.png)

*Figure 61 : Après le pare-feu : client1 obtient toujours son adresse de Kea*

Test hors LAN : depuis le PC Windows (192.168.1.183), `nslookup srv-web.groupe10.lab 192.168.1.184` n'obtient que des délais dépassés. Le blocage est visible dans le journal de ns1 (figure suivante).


### 9.4 Analyse des journaux

Les paquets bloqués sont cherchés dans le journal du noyau :

```
sudo journalctl -k --since "10 min ago" | grep "UFW BLOCK" | grep "DPT=53"
```

![Figure 62](captures/figure-62.png)

*Figure 62 : Journal du noyau : requête DNS bloquée par ufw*

La ligne `[UFW BLOCK]` indique l'adresse source (`SRC=192.168.1.183`, le PC Windows), la carte d'arrivée (`IN=eth0`), le protocole (`PROTO=UDP`) et le port visé (`DPT=53`).

```
sudo journalctl -u named --since today --no-pager | grep -i -E "denied|refused"
```

![Figure 63](captures/figure-63.png)

*Figure 63 : Journal de BIND sur ns1 : requêtes et transferts refusés*

| Lignes du journal | Signification |
|---|---|
| 192.168.1.184 … query (cache) … denied | Requête hors LAN refusée par l'ACL (test de l'étape 1) |
| notify to 192.168.10.11 failed: connection refused | ns2 n'écoutait pas encore sur son adresse (voir la partie 10) |
| 192.168.10.100 … zone transfer … denied | Transfert demandé par client1, refusé |
| 192.168.10.11 … zone transfer … denied | Transfert demandé par ns2 sans la clé TSIG, refusé |


## 10. Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| sudo bloqué après le renommage de la VM | Le nouveau nom n'était pas dans /etc/hosts : sudo le cherchait dans le DNS | Attendre la fin du délai, puis corriger la ligne 127.0.1.1 de /etc/hosts |
| ns2 injoignable (connection refused) | BIND avait démarré avant que ZeroTier donne l'adresse 192.168.10.11 | Redémarrage de named sur ns2 |
| Kea refuse de démarrer | L'adresse 192.168.10.5 n'était pas encore sur la carte ZeroTier de Marième | Ajout de l'adresse dans ZeroTier, puis nouveau test |
| noVNC inaccessible | Page ouverte dans le navigateur de Windows, alors que le tunnel est sur la VM | Page ouverte dans Firefox, sur la VM |
| Réponse NXDOMAIN | Faute de frappe : group10.lab au lieu de groupe10.lab | Commande corrigée |
| nslookup sans réponse depuis Windows | Serveur DNS non précisé : la question est partie vers la box | Préciser le serveur : nslookup <nom> 192.168.1.184 |

![Figure 64](captures/figure-64.png)

*Figure 64 : ns2 n'écoutait pas encore sur 192.168.10.11*

Le journal de ns1 (figure de la partie 9.4) confirme ce problème : les notifications envoyées à ns2 échouaient avec « connection refused ».

![Figure 65](captures/figure-65.png)

*Figure 65 : Kea : adresse 192.168.10.5 absente de la carte ZeroTier*

![Figure 66](captures/figure-66.png)

*Figure 66 : noVNC ouvert par erreur dans le navigateur de Windows*

![Figure 67](captures/figure-67.png)

*Figure 67 : Faute de frappe group10.lab : la question part vers les serveurs racines d'Internet*

![Figure 68](captures/figure-68.png)

*Figure 68 : nslookup sans serveur précisé : la question part vers la box (LiveboxFibre)*


## 11. Conclusion

Les VM des deux PC, situés dans deux maisons, ont fonctionné comme un seul réseau grâce à ZeroTier. ns1 fait autorité pour groupe10.lab et sa zone inverse et sert de cache au réseau. Kea distribue les adresses et les paramètres DNS. ns2 recopie les zones et prend le relais si ns1 s'arrête. Les transferts sont signés par TSIG, la version de BIND est masquée et le port 53 n'est ouvert qu'au réseau du TP.
