# TP VNC & noVNC

**École Supérieure Polytechnique (ESP) – Université Cheikh Anta Diop**
Licence 3 GLSI-A – Services Réseaux Avancés

Réalisé par : Ndèye Marième Ndoye
Professeur : Dr Keba Gueye

---

# TP VNC : configuration et utilisation de VNC

## Objectif et environnement

Ce TP consiste à installer un serveur VNC sur une machine virtuelle Ubuntu pour la contrôler à distance depuis un PC Windows, puis à sécuriser cette connexion avec un tunnel SSH.

Le serveur VNC est une machine virtuelle Ubuntu 24.04 (VirtualBox) d’adresse IP `192.168.1.12`, avec le logiciel TigerVNC et le bureau XFCE. Le client est un PC Windows avec TigerVNC Viewer.

## Partie 1 : installation et configuration du serveur

**Mise à jour et installation.** Le système est mis à jour (`sudo apt update && sudo apt upgrade -y`), puis TigerVNC et XFCE sont installés (`tigervnc-standalone-server`, `xfce4`, `xfce4-goodies`).

**Initialisation.** La commande `vncserver :2` crée la configuration initiale et demande le mot de passe VNC. J’ai utilisé l’affichage `:2`, qui correspond au port 5902. Le serveur est ensuite arrêté avec `vncserver -kill :2` pour modifier sa configuration.

**Fichier xstartup.** Ce fichier indique à TigerVNC de lancer le bureau XFCE quand la session démarre (Figure 1). Je l’ai rendu exécutable avec `chmod +x ~/.vnc/xstartup`.

![Figure 1 : Fichier ~/.vnc/xstartup](images/fig01.png)

*Figure 1 : Fichier ~/.vnc/xstartup*

**Relance du serveur.** La commande `vncserver :2` démarre la session avec la nouvelle configuration. Le serveur écoute sur le port 5902 (Figure 2).

![Figure 2 : Droits d’exécution de xstartup et lancement du serveur sur :2](images/fig02.jpg)

*Figure 2 : Droits d’exécution de xstartup et lancement du serveur sur :2*

## Partie 2 : connexion depuis la machine cliente

TigerVNC Viewer est installé sur le PC Windows. La connexion se fait avec l’adresse IP de la VM suivie du numéro d’affichage (Figure 3), puis avec le mot de passe VNC (Figure 4). L’avertissement « connexion non sécurisée » indique que le trafic VNC n’est pas chiffré, ce que corrige la Partie 3.

![Figure 3 : Saisie de l’adresse du serveur VNC (192.168.1.12:2)](images/fig03.jpg)

*Figure 3 : Saisie de l’adresse du serveur VNC (192.168.1.12:2)*

![Figure 4 : Authentification par mot de passe VNC](images/fig04.jpg)

*Figure 4 : Authentification par mot de passe VNC*

Le bureau XFCE de la VM s’affiche sur le PC (Figure 5). Un terminal ouvert dans ce bureau exécute `ip a` : l’adresse `192.168.1.12` s’affiche, ce qui confirme que les commandes sont exécutées sur la VM (Figure 6).

![Figure 5 : Bureau XFCE de la VM affiché dans TigerVNC](images/fig05.jpg)

*Figure 5 : Bureau XFCE de la VM affiché dans TigerVNC*

![Figure 6 : Terminal du bureau distant : résultat de ip a](images/fig06.jpg)

*Figure 6 : Terminal du bureau distant : résultat de ip a*

## Partie 3 : sécurisation par tunnel SSH

**Création du tunnel.** Depuis PowerShell, la commande `ssh -L 5902:localhost:5902 marieme@192.168.1.12` redirige le port 5902 du PC vers le port 5902 de la VM à travers une connexion SSH chiffrée (Figure 7). La fenêtre doit rester ouverte pendant l’utilisation du tunnel.

![Figure 7 : Création du tunnel SSH depuis Windows](images/fig07.png)

*Figure 7 : Création du tunnel SSH depuis Windows*

**Connexion via le tunnel.** Dans TigerVNC, la connexion se fait sur `localhost:5902` au lieu de l’adresse IP de la VM (Figure 8). La fenêtre d’informations confirme que l’hôte est `localhost`, port 5902 (Figure 9).

![Figure 8 : Connexion TigerVNC sur localhost:5902](images/fig08.jpg)

*Figure 8 : Connexion TigerVNC sur localhost:5902*

![Figure 9 : Informations de la connexion VNC (hôte localhost, port 5902)](images/fig09.jpg)

*Figure 9 : Informations de la connexion VNC (hôte localhost, port 5902)*

**Vérification du chiffrement.** Les journaux SSH de la VM contiennent la ligne `Accepted password for marieme`, qui prouve que la connexion est passée par SSH (Figure 10). La commande `ss -tn | grep 5902` montre une connexion établie depuis `127.0.0.1` : le serveur VNC reçoit le trafic par le tunnel et non directement depuis le réseau (Figure 11).

![Figure 10 : Journaux SSH : connexion acceptée pour marieme](images/fig10.png)

*Figure 10 : Journaux SSH : connexion acceptée pour marieme*

![Figure 11 : Connexion VNC établie depuis 127.0.0.1 (tunnel SSH)](images/fig11.png)

*Figure 11 : Connexion VNC établie depuis 127.0.0.1 (tunnel SSH)*

## Conclusion

J’ai installé un serveur VNC sur Ubuntu, je m’y suis connectée depuis Windows, puis j’ai sécurisé la connexion avec un tunnel SSH. Sans tunnel, le trafic VNC n’est pas chiffré ; avec le tunnel, il passe par SSH et la connexion se fait sur `localhost`.

---

# TP noVNC : accès au bureau distant par un navigateur web

## Objectif

Ce TP consiste à accéder au bureau d’une machine Linux depuis un navigateur web grâce à noVNC, puis à sécuriser cet accès avec un tunnel SSH. Le serveur est la machine virtuelle Ubuntu du TP précédent (adresse IP `192.168.1.12`), qui utilise TigerVNC et XFCE. Le système est déjà à jour et TigerVNC est déjà installé depuis le TP VNC.

## Étape 1 : installation de noVNC et de Websockify

J’ai installé `git`, puis cloné le dépôt noVNC dans le dossier `/opt` (Figure 12). Le contenu du dossier `/opt/noVNC` confirme que le clonage a réussi (Figure 13).

![Figure 12 : Clonage du dépôt noVNC dans /opt](images/fig12.png)

*Figure 12 : Clonage du dépôt noVNC dans /opt*

![Figure 13 : Contenu du dossier /opt/noVNC](images/fig13.jpg)

*Figure 13 : Contenu du dossier /opt/noVNC*

Websockify est nécessaire pour servir noVNC. Je l’ai installé avec `sudo apt install websockify`, à la place de `pip3`. La commande `which websockify` confirme son installation (Figure 14).

![Figure 14 : Vérification de l’installation de Websockify](images/fig14.png)

*Figure 14 : Vérification de l’installation de Websockify*

## Étape 2 : configuration du serveur VNC

Le serveur VNC tournait déjà sur l’affichage `:2` (Figure 15). Le fichier `xstartup` est déjà configuré pour lancer XFCE. Je l’ai rendu exécutable avec `chmod +x ~/.vnc/xstartup`, puis j’ai arrêté la session avec `vncserver -kill :2` (Figure 16).

![Figure 15 : Le serveur VNC tourne déjà sur :2](images/fig15.png)

*Figure 15 : Le serveur VNC tourne déjà sur :2*

![Figure 16 : Droits d’exécution de xstartup et arrêt de la session :2](images/fig16.png)

*Figure 16 : Droits d’exécution de xstartup et arrêt de la session :2*

J’ai ensuite relancé le serveur avec `vncserver :2` pour appliquer la configuration. Il écoute sur le port 5902 (Figure 17).

![Figure 17 : Relance du serveur VNC sur :2 (port 5902)](images/fig17.png)

*Figure 17 : Relance du serveur VNC sur :2 (port 5902)*

## Étape 3 : lancement de noVNC et accès par le navigateur

Depuis `/opt/noVNC`, la commande `./utils/novnc_proxy --vnc localhost:5902` lance Websockify. Il écoute sur le port 6080 et transmet les connexions au serveur VNC sur le port 5902 (Figure 18). Ce terminal doit rester ouvert.

![Figure 18 : Lancement de noVNC avec novnc_proxy](images/fig18.png)

*Figure 18 : Lancement de noVNC avec novnc_proxy*

Depuis le PC Windows, j’ouvre l’adresse `http://192.168.1.12:6080/vnc.html` dans le navigateur. La page noVNC s’affiche avec le bouton **Connecter**. Le navigateur indique « Non sécurisé », car la connexion se fait en HTTP, sans chiffrement (Figure 19).

![Figure 19 : Page noVNC ouverte avec l’adresse IP de la VM](images/fig19.png)

*Figure 19 : Page noVNC ouverte avec l’adresse IP de la VM*

## Étape 5 : sécurisation avec un tunnel SSH

Depuis PowerShell, la commande `ssh -L 6080:localhost:6080 marieme@192.168.1.12` redirige le port 6080 du PC vers le port 6080 de la VM à travers SSH. La fenêtre reste ouverte pendant l’utilisation du tunnel (Figure 20).

![Figure 20 : Création du tunnel SSH depuis Windows](images/fig20.png)

*Figure 20 : Création du tunnel SSH depuis Windows*

Je me connecte ensuite à noVNC avec l’adresse `http://localhost:6080/vnc.html` (Figure 21). Après un clic sur **Connecter**, le mot de passe VNC est demandé (Figure 22), puis le bureau XFCE de la VM s’affiche dans le navigateur (Figure 23).

![Figure 21 : Page noVNC ouverte via le tunnel (localhost:6080)](images/fig21.png)

*Figure 21 : Page noVNC ouverte via le tunnel (localhost:6080)*

![Figure 22 : Saisie du mot de passe VNC](images/fig22.png)

*Figure 22 : Saisie du mot de passe VNC*

![Figure 23 : Bureau XFCE de la VM affiché dans le navigateur](images/fig23.jpg)

*Figure 23 : Bureau XFCE de la VM affiché dans le navigateur*

## Étape 6 : tests et vérification

**Connexion VNC.** Dans le bureau affiché dans le navigateur, j’ai ouvert un terminal et exécuté la commande `ls`. Elle affiche le contenu de `/opt/noVNC`, ce qui prouve que les commandes s’exécutent bien sur la VM (Figure 24).

![Figure 24 : Terminal du bureau distant dans le navigateur](images/fig24.jpg)

*Figure 24 : Terminal du bureau distant dans le navigateur*

**Stabilité du service.** Après le redémarrage de la VM, la commande `ss -tlnp | grep -E '5902|6080'` montre le serveur VNC en écoute sur le port 5902, mais aucune ligne pour le port 6080. noVNC ne démarre donc pas automatiquement : il faut le relancer avec `novnc_proxy` (Figure 25).

![Figure 25 : Ports en écoute après le redémarrage de la VM](images/fig25.png)

*Figure 25 : Ports en écoute après le redémarrage de la VM*

## Questions de réflexion

### Quelle est l’utilité de Websockify dans l’architecture de noVNC ?

Le navigateur communique en WebSocket, alors que le serveur VNC utilise le protocole RFB sur TCP. Websockify fait le lien entre les deux : il reçoit les connexions WebSocket du navigateur (port 6080) et les transmet au serveur VNC (port 5902), en traduisant les échanges dans les deux sens. Sans lui, un navigateur ne pourrait pas se connecter à un serveur VNC.

### Quelles sont les différences entre noVNC et les autres clients VNC standards ?

noVNC est un client web (HTML5 et JavaScript) qui fonctionne dans le navigateur, sans installation. Il passe par Websockify et se connecte au port 6080. Un client standard (TigerVNC Viewer, RealVNC) est une application à installer sur la machine cliente et se connecte directement au port du serveur VNC (5902). noVNC fonctionne sur tout appareil doté d’un navigateur, alors qu’un client standard dépend du système d’exploitation.

### Quels sont les avantages et inconvénients de noVNC par rapport à une application VNC native ?

Avantages : aucune installation côté client, accès depuis n’importe quel appareil avec un navigateur, déploiement simple. Inconvénients : performances et fonctionnalités plus limitées qu’un client natif, composant supplémentaire à installer et à lancer (Websockify), et trafic non chiffré par défaut (HTTP), d’où l’intérêt du tunnel SSH.

## Conclusion

J’ai mis en place noVNC pour accéder au bureau de la VM depuis un navigateur, puis j’ai sécurisé l’accès avec un tunnel SSH. Sans tunnel, la connexion se fait en HTTP, sans chiffrement ; avec le tunnel, elle passe par SSH et se fait sur `localhost`.
