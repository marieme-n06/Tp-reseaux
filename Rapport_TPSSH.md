<p align="center">
  <img src="images/logo_ucad.png" alt="Logo UCAD" width="160">
</p>

<p align="center">Université Cheikh Anta Diop de Dakar (UCAD)<br>École Supérieure Polytechnique (ESP)</p>

<h1 align="center">TP : Mise en place du protocole SSH</h1>

<p align="center">Réalisé par :<br>Adja Soukeye Faye<br>Ndèye Marième Ndoye</p>

<p align="center">Classe : L3-GLSI-A<br>Année universitaire 2026-2027</p>

---

## Environnement de travail

Les deux membres du binôme n'étant pas sur le même réseau local, nous avons relié nos machines avec le réseau privé virtuel ZeroTier. Chaque machine a reçu une adresse IP virtuelle, qui remplace les adresses 192.168.1.x du sujet :

- Serveur SSH (Kali Linux) : 10.117.149.15
- Client Windows : 10.117.149.136
- Client Linux (machine virtuelle Ubuntu) : 10.117.149.203

Le compte maradja, créé sur le serveur, remplace le compte mame du sujet.

## Étape 1 : Installation du serveur SSH

Sur la machine serveur (Kali Linux), on installe le paquet openssh-server, qui fournit le service sshd. Ce service attend les connexions sur le port 22. La commande systemctl enable active son démarrage automatique au lancement du système, et systemctl start le démarre immédiatement. On vérifie ensuite que le service est actif et que le port 22 est bien en écoute.

Installation du paquet openssh-server :

![installation openssh server](images/01_installation_openssh_server.png)

Activation du service au démarrage du système :

![activation service ssh](images/02_activation_service_ssh.png)

Démarrage du service et vérification de son état (active (running)) :

![demarrage statut ssh](images/03_demarrage_statut_ssh.png)

Vérification que le port 22 est ouvert : sshd écoute sur 0.0.0.0:22 et [::]:22.

![verification port 22](images/04_verification_port_22.png)

## Étape 2 : Connexion SSH depuis le client Windows

Depuis le client Windows, on se connecte au serveur avec la commande ssh maradja@10.117.149.15. À la première connexion, le client affiche l'empreinte de la clé du serveur et demande de la confirmer ; elle est ensuite enregistrée dans le fichier known_hosts du client. Après saisie du mot de passe du compte maradja, on obtient un terminal sur le serveur Kali.

Connexion du client Windows au serveur SSH :

![connexion client windows](images/05_connexion_client_windows.png)

## Étape 3 : Configuration des clés SSH

L'authentification par clés permet de se connecter sans mot de passe. La commande ssh-keygen génère une paire de clés : une clé privée (id_rsa), qui reste sur la machine, et une clé publique (id_rsa.pub), qui peut être partagée. Conformément au sujet, la paire est générée sur le serveur, puis la clé publique est copiée sur le client Linux avec ssh-copy-id, qui l'ajoute au fichier ~/.ssh/authorized_keys. La machine qui possède la clé privée peut ensuite se connecter au client sans saisir de mot de passe.

Génération d'une paire de clés RSA de 4096 bits sur le serveur :

![generation cles rsa](images/06_generation_cles_rsa.png)

Vérification de la présence du dossier .ssh :

![presence dossier ssh](images/07_presence_dossier_ssh.png)

Vérification de la présence des fichiers id_rsa (clé privée) et id_rsa.pub (clé publique) :

![presence fichiers cles](images/08_presence_fichiers_cles.png)

Contenu de la clé publique :

![contenu cle publique](images/09_contenu_cle_publique.png)

Copie de la clé publique sur le client Linux (10.117.149.203). Le mot de passe du client est demandé une seule fois :

![copie cle ssh copy id](images/10_copie_cle_ssh_copy_id.png)

Présence de la clé publique dans le fichier authorized_keys du client. Elle est identique à celle du serveur :

![authorized keys client](images/11_authorized_keys_client.jpeg)

Test de connexion depuis le serveur vers le client : aucun mot de passe n'est demandé.

![connexion sans mot de passe](images/12_connexion_sans_mot_de_passe.png)

## Étape 4 : Tunnel SSH

Un tunnel SSH fait passer un autre protocole, ici HTTP et MySQL, à l'intérieur d'une connexion SSH chiffrée. Le client ouvre un port sur sa propre machine ; tout ce qui arrive sur ce port est transporté dans la connexion SSH jusqu'au serveur, qui le transmet au service visé. Seul le port 22 est utilisé sur le réseau, le trafic est chiffré, et l'on peut atteindre des services qui n'écoutent qu'en local sur le serveur.

Dans la commande ssh -L 1024:localhost:80 maradja@10.117.149.15, l'option -L crée une redirection locale : le port 1024 du client est redirigé vers le port 80 de localhost, c'est-à-dire du serveur lui-même.

Mise en place du serveur web Apache et test local de la page :

![serveur web apache](images/13_serveur_web_apache.png)

Création de la base de données tp_ssh et de l'utilisateur tpuser sous MariaDB :

![creation base mariadb](images/14_creation_base_mariadb.png)

Vérification des ports : Apache écoute sur le port 80, et MariaDB uniquement en local sur 127.0.0.1:3306.

![verification ports 80 3306](images/15_verification_ports_80_3306.png)

Création du tunnel vers le serveur web depuis le client Windows (port local 1024 vers le port 80 du serveur) :

![tunnel serveur web](images/16_tunnel_serveur_web.png)

Accès à la page web du serveur depuis le navigateur du client, à l'adresse http://localhost:1024 :

![page web via tunnel](images/17_page_web_via_tunnel.png)

Création du tunnel vers la base de données (port local 3307 vers le port 3306 du serveur). Le port 3307 est utilisé côté client car le port 3306 y est déjà occupé par MySQL :

![tunnel base de donnees](images/18_tunnel_base_de_donnees.png)

Connexion à la base de données à travers le tunnel : le serveur répond en tant que MariaDB et la table etudiants est lisible.

![connexion base via tunnel](images/19_connexion_base_via_tunnel.png)
