# TP RDP

**École Supérieure Polytechnique (ESP) – Université Cheikh Anta Diop**
Licence 3 GLSI-A – Services Réseaux Avancés

Réalisé par : Ndèye Marième Ndoye
Professeur : Dr Keba Gueye

---

# TP RDP : configuration et utilisation de Remote Desktop Protocol

## Objectif et environnement

Ce TP consiste à configurer et à utiliser le protocole RDP (Remote Desktop Protocol, port TCP 3389) pour accéder à distance au bureau d’une machine.

Je disposais d’un PC Windows Pro (`DESKTOP-FDUL0V2`, adresse IP `192.168.1.5`) et d’une machine virtuelle Ubuntu sous VirtualBox. Le PC Windows sert de serveur RDP pour les Parties 1 et 3, et la machine virtuelle sert de serveur pour la Partie 4. La Partie 2 (client Windows) est réalisée dans la Partie 4, avec l’outil Connexion Bureau à distance.

## Partie 1 : activer le Bureau à distance sur le serveur Windows

**Version de Windows.** Le serveur RDP exige l’édition Pro, Enterprise ou Education (la version Home ne convient pas). Mon PC est en édition Pro.

**Activation.** Dans Paramètres, Système, Bureau à distance, j’ai activé l’option Bureau à distance (Figure 1).

![Figure 1 : Bureau à distance activé dans les paramètres Windows](images/fig01.jpg)

*Figure 1 : Bureau à distance activé dans les paramètres Windows*

**Utilisateurs autorisés.** Les administrateurs peuvent déjà se connecter en RDP. J’ai créé un compte local `rdp` et je l’ai ajouté au groupe des utilisateurs du Bureau à distance, pour me connecter avec ce compte depuis la machine virtuelle.

**Pare-feu.** Dans le Pare-feu Windows Defender, les règles Bureau à distance (TCP-In et UDP-In) sont activées pour les réseaux privé et public (Figure 2).

![Figure 2 : Règles Bureau à distance autorisées dans le pare-feu](images/fig02.png)

*Figure 2 : Règles Bureau à distance autorisées dans le pare-feu*

## Partie 3 : connexion depuis un client Linux

Sur la machine virtuelle Ubuntu, j’ai installé le client RDP Remmina avec la commande `sudo apt install remmina remmina-plugin-rdp -y` (Figure 3).

![Figure 3 : Installation de Remmina](images/fig03.png)

*Figure 3 : Installation de Remmina*

Dans Remmina, j’ai créé une nouvelle connexion : protocole RDP, serveur `192.168.1.5` (l’adresse du PC Windows), nom d’utilisateur `rdp` et son mot de passe. J’ai ensuite cliqué sur Enregistrer et se connecter (Figure 4).

![Figure 4 : Configuration de la connexion dans Remmina](images/fig04.png)

*Figure 4 : Configuration de la connexion dans Remmina*

Remmina affiche les détails du certificat du serveur (sujet `DESKTOP-FDUL0V2`). J’ai accepté le certificat (Figure 5).

![Figure 5 : Certificat du serveur affiché par Remmina](images/fig05.jpg)

*Figure 5 : Certificat du serveur affiché par Remmina*

L’authentification avec le compte `rdp` fonctionne. Windows indique qu’un autre utilisateur est actuellement connecté sur le PC (ma session) et demande de confirmer la déconnexion, car il n’autorise qu’une session à la fois (Figure 6).

![Figure 6 : Message de Windows : un autre utilisateur est connecté](images/fig06.jpg)

*Figure 6 : Message de Windows : un autre utilisateur est connecté*

## Partie 4 : activation du service RDP sous VirtualBox

VirtualBox peut offrir lui-même un accès RDP à une machine virtuelle. J’ai installé l’Extension Pack de VirtualBox, nécessaire pour cette fonction. Dans Configuration, Affichage, Bureau à distance, j’ai coché Activer le serveur. J’ai utilisé le port 3390, car le port 3389 est déjà utilisé par le Bureau à distance de Windows. La méthode d’authentification est Aucune (Figure 7).

![Figure 7 : Serveur RDP de VirtualBox activé (port 3390)](images/fig07.jpg)

*Figure 7 : Serveur RDP de VirtualBox activé (port 3390)*

Après le démarrage de la machine virtuelle, la connexion se fait avec l’adresse IP de la machine physique. La commande `ipconfig` donne l’adresse IPv4 `192.168.1.5` (Figure 8).

![Figure 8 : Adresse IPv4 de la machine physique (ipconfig)](images/fig08.png)

*Figure 8 : Adresse IPv4 de la machine physique (ipconfig)*

Comme client, j’utilise l’outil Connexion Bureau à distance de Windows (`mstsc`). Dans le champ Ordinateur, je saisis l’adresse de la machine physique suivie du port : `192.168.1.5:3390` (Figure 9).

![Figure 9 : Connexion Bureau à distance vers 192.168.1.5:3390](images/fig09.png)

*Figure 9 : Connexion Bureau à distance vers 192.168.1.5:3390*

Windows affiche un avertissement sur le certificat : il a été généré par VirtualBox (nom `Ubuntu1`) et ne correspond pas à l’adresse saisie. Il s’agit de ma propre machine, donc je clique sur Oui pour continuer (Figure 10).

![Figure 10 : Avertissement sur le certificat de l’ordinateur distant](images/fig10.png)

*Figure 10 : Avertissement sur le certificat de l’ordinateur distant*

Le bureau Ubuntu de la machine virtuelle s’affiche dans la fenêtre de Connexion Bureau à distance (Figure 11). J’ai ouvert un terminal et exécuté la commande `ip a`, ce qui confirme que les commandes s’exécutent sur la machine virtuelle (Figure 12).

![Figure 11 : Bureau Ubuntu affiché dans la fenêtre RDP](images/fig11.jpg)

*Figure 11 : Bureau Ubuntu affiché dans la fenêtre RDP*

![Figure 12 : Terminal de la machine virtuelle : résultat de ip a](images/fig12.jpg)

*Figure 12 : Terminal de la machine virtuelle : résultat de ip a*

## Conclusion

J’ai activé le Bureau à distance sur Windows et je m’y suis connectée depuis la machine virtuelle Ubuntu avec Remmina. J’ai ensuite activé le serveur RDP de VirtualBox et je me suis connectée à la machine virtuelle depuis Windows avec Connexion Bureau à distance. Ce TP montre que RDP permet de prendre le contrôle d’un poste à distance, qu’il soit physique ou virtuel.
