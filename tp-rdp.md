# TP : Configuration et utilisation de Remote Desktop Protocol (RDP)

| | |
|---|---|
| **Module** | Services Réseaux Avancés (L3-A GLSI) |
| **Enseignant** | Dr GUEYE |
| **Établissement** | École Supérieure Polytechnique de Dakar (ESP/UCAD), DGI |
| **Année universitaire** | 2026-2027 |
| **Réalisé par** | Khadijatou Oumy Traore (travail individuel) |

---

## 1. Introduction

RDP (*Remote Desktop Protocol*) est le protocole de bureau à distance développé par Microsoft. Il fonctionne sur le port **3389** en TCP (et en UDP pour certains flux). Il transmet l'affichage de la session distante, les événements du clavier et de la souris, le presse-papiers, et peut rediriger des ressources locales (imprimantes, lecteurs, son) vers la session distante.

Le sujet prévoit un serveur Windows (Pro, Enterprise ou Education) et une connexion depuis un client Windows puis Linux. L'objectif du TP est de mettre en place un accès RDP, de s'y connecter depuis deux types de clients, puis de le sécuriser. Comme je travaille sur un MacBook Pro M1 avec des machines virtuelles UTM, j'ai adapté le sujet : le serveur RDP est une machine Ubuntu équipée de **xrdp**, une implémentation libre du serveur RDP pour Linux. Les écarts avec le sujet sont listés dans la section 2.

## 2. Environnement de travail

| Élément | Valeur |
|---|---|
| Serveur RDP | VM Ubuntu 25.10 (aarch64), nom d'hôte `ErenUbuntu`, créée avec UTM |
| Adresse du serveur | `192.168.65.5` (réseau partagé UTM), puis `192.168.1.30` (mode ponté, voir section 8.1) |
| Logiciel serveur | xrdp, session XFCE |
| Client 1 | MacBook Pro M1 (macOS), Windows App de Microsoft |
| Client 2 | VM « Ubuntu 2 » (UTM), nom d'hôte `client-Apple-Virtualization-Generic-Platform`, adresse `192.168.1.31`, client Remmina |
| Utilisateur sur le serveur | `oumy` (compte standard, sans connexion en root) |

Avant de commencer, j'ai relevé les caractéristiques du serveur et vérifié que le Mac le joignait :

```bash
lsb_release -d; uname -m; hostname -I
ping -c 3 192.168.65.5
```

![Environnement du serveur : version d'Ubuntu, architecture et adresses IP](images/rdp-01-environnement.png)

![Ping du Mac vers le serveur](images/rdp-01b-ping-mac.png)

**Écarts avec le sujet.**

| Sujet | Ce que j'ai fait | Raison |
|---|---|---|
| Serveur Windows Pro/Enterprise/Education | Serveur xrdp sur Ubuntu 25.10 | Avec un Mac M1, une VM Windows ARM demande beaucoup de disque et de mémoire en plus de mes deux VM Ubuntu déjà installées |
| Paramètres, Système, Bureau à distance | Installation du paquet `xrdp` | Il n'existe pas d'interface équivalente sous Ubuntu |
| Groupe « Utilisateurs du Bureau à distance » | Compte Linux `oumy` | xrdp authentifie avec les comptes locaux de la machine (section 3.3) |
| Règles « Bureau à distance (TCP-In / UDP-In) » du pare-feu Windows | Vérification de `ufw` | Pare-feu d'Ubuntu, trouvé inactif (section 3.4) |
| Client `mstsc` | Windows App sur macOS | `mstsc` n'existe que sous Windows |
| Partie 4 : serveur RDP de VirtualBox | Non réalisée | Voir section 6 |
| Réseau partagé UTM | Mode ponté (*Bridged*) | Les deux VM ne se voyaient pas en réseau partagé (section 8.1) |
| Non demandé | Tunnel SSH pour sécuriser RDP | Recommandation du cours, voir section 7 |

## 3. Partie 1 : installation et configuration du serveur RDP

### 3.1 Installation

```bash
sudo apt -o Acquire::ForceIPv4=true install xrdp -y
```

![Installation de xrdp](images/rdp-02-installation-xrdp.png)

Je vérifie ensuite que le service est actif et que le port 3389 est en écoute :

```bash
systemctl status xrdp --no-pager
ss -tuln | grep 3389
```

![Service xrdp actif et port 3389 en écoute](images/rdp-03-service-xrdp.png)

### 3.2 Configuration de la session

xrdp doit savoir quel bureau lancer, comme `xstartup` pour VNC. Je crée un fichier `~/.xsession` et j'ajoute l'utilisateur système `xrdp` au groupe `ssl-cert`, qui lui donne accès à la clé du certificat :

```bash
echo "xfce4-session" > ~/.xsession
sudo adduser xrdp ssl-cert
sudo systemctl restart xrdp
```

Ces commandes n'affichent rien quand elles réussissent. Pour contrôler le résultat, j'ai relu le fichier et les groupes :

```bash
cat ~/.xsession
id xrdp
systemctl is-active xrdp
```

![Fichier .xsession, groupes de l'utilisateur xrdp et état du service](images/rdp-04-configuration-session.png)

Cette première version du fichier s'est révélée insuffisante : j'ai dû la compléter pour obtenir un bureau (section 8.3).

### 3.3 Utilisateurs autorisés

Sous Windows, seuls les administrateurs et les comptes ajoutés au groupe « Utilisateurs du Bureau à distance » peuvent se connecter. Avec xrdp, l'authentification passe par les comptes locaux de la machine : tout utilisateur Linux disposant d'un mot de passe valide peut ouvrir une session. J'ai utilisé le seul compte `oumy`, sans restriction supplémentaire. Le fichier de configuration du gestionnaire de sessions de xrdp contient des directives pour limiter l'accès par groupe, que je n'ai pas utilisées.

Le mot de passe demandé est celui du **compte Linux**, et non le mot de passe VNC du TP précédent, qui est un secret distinct.

### 3.4 Pare-feu

L'équivalent d'Ubuntu pour la vérification des règles du pare-feu Windows est `ufw` :

```bash
sudo ufw status
```

Le résultat est `Status: inactive` : le pare-feu n'est pas activé sur cette machine, aucune règle ne bloque donc le port 3389. Sur une machine exposée, il faudrait l'activer et ouvrir uniquement le port nécessaire avec `sudo ufw allow 3389/tcp`. Dans mon cas, la protection viendra de la limitation de l'écoute du serveur (section 7).

![État du pare-feu ufw](images/rdp-05-pare-feu.png)

## 4. Partie 2 : connexion depuis un client macOS

Sur le Mac, j'ai installé **Windows App**, le client RDP de Microsoft qui a remplacé Microsoft Remote Desktop. J'y ai ajouté un PC avec l'adresse du serveur (`192.168.65.5` à ce stade) et le nom d'affichage `Oumy`.

![Fiche de connexion dans Windows App](images/rdp-06-configuration-client.png)

À la première connexion, le client affiche un avertissement de certificat : il n'a pas pu vérifier le certificat jusqu'à une autorité racine et prévient que la connexion peut ne pas être sécurisée.

![Avertissement de certificat de Windows App](images/rdp-07-certificat.png)

Ce comportement est attendu : xrdp génère son propre certificat, qu'aucune autorité de certification n'a signé. Le client ne peut donc pas en vérifier l'origine, et c'est à l'utilisateur de décider s'il fait confiance à la machine. Ici je connais le serveur, j'ai accepté.

Une fois le certificat accepté et les identifiants saisis (`oumy`, sans `@ErenUbuntu`, voir section 8.2), le bureau XFCE du serveur s'affiche dans la fenêtre de Windows App.

![Bureau distant affiché dans Windows App](images/rdp-08-bureau-distant.png)

Pour vérifier que le clavier et la souris agissent sur la machine distante, j'ai ouvert un terminal dans cette session et lancé :

```bash
hostname -I
whoami
```

![Test d'interaction dans la session distante](images/rdp-09-test-interaction.png)

## 5. Partie 3 : connexion depuis un client Linux (Remmina)

Cette partie utilise la VM « Ubuntu 2 », qui a dû être reconfigurée au niveau réseau pour joindre le serveur (section 8.1). J'y ai installé Remmina et son plugin RDP :

```bash
sudo apt -o Acquire::ForceIPv4=true update
sudo apt -o Acquire::ForceIPv4=true install remmina remmina-plugin-rdp -y
```

![Installation de Remmina](images/rdp-10-installation-remmina.png)

J'ai créé une connexion en choisissant le protocole **RDP – Remote Desktop Protocol**, avec le serveur `192.168.1.30`, l'utilisateur `oumy` et son mot de passe Linux.

![Configuration de la connexion dans Remmina](images/rdp-11-remmina-configuration.png)

Remmina demande lui aussi d'accepter le certificat du serveur, pour la même raison qu'avec Windows App.

![Certificat présenté à Remmina](images/rdp-12-remmina-certificat.png)

Le bureau s'affiche ensuite dans la fenêtre de Remmina. Comme pour le Mac, j'ai ouvert un terminal et lancé `hostname -I` et `whoami`.

![Bureau distant dans Remmina](images/rdp-13-remmina-bureau.png)

**Session reprise.** Quand j'ai connecté Remmina alors que la session de Windows App était encore ouverte, celle du Mac a été déconnectée. Le journal du gestionnaire de sessions de xrdp explique pourquoi : il ne crée pas une nouvelle session pour le même utilisateur, il rattache la nouvelle connexion à la session existante.

```
[INFO ] ++ reconnected session: username oumy, display :10.0, session_pid 6657, ip ::ffff:192.168.65.1
```

Je n'ai pas conservé de capture de ce moment. Dans le sujet, la même situation sous Windows fait apparaître un message indiquant qu'un autre utilisateur est connecté et demandant s'il faut continuer.

Je n'ai modifié aucune option de Remmina (qualité, résolution, presse-papiers).

## 6. Partie 4 : RDP et virtualisation (non réalisée)

Le sujet demande d'activer le serveur RDP intégré de VirtualBox pour accéder à une VM. Je n'ai pas réalisé cette partie : j'ai désinstallé VirtualBox, qui s'est mise à planter sur mon Mac alors qu'elle fonctionnait au début, et mes deux machines virtuelles ont été créées avec UTM. L'accès à distance à une VM est tout de même couvert par ce TP : j'ai accédé au bureau d'une VM par RDP (xrdp), et par SSH pour l'administration.

## 7. Sécurisation de l'accès RDP par tunnel SSH

Le cours rappelle que RDP a fait l'objet de nombreuses attaques par force brute et de vulnérabilités critiques, et qu'il ne faut jamais exposer directement le port 3389 sur un réseau non maîtrisé : il faut passer par un VPN ou une passerelle. Pour reprendre la démarche du TP VNC, j'ai fermé le port 3389 au réseau et fait passer RDP dans un tunnel SSH.

### 7.1 Constat : le serveur écoute sur toutes les interfaces

Après l'installation, xrdp écoute sur `0.0.0.0:3389` : n'importe quelle machine du réseau peut tenter de s'y connecter.

```bash
ss -tuln | grep 3389
```

![xrdp à l'écoute sur toutes les interfaces](images/rdp-16-ecoute-reseau.png)

### 7.2 Limiter l'écoute à l'interface locale

Dans `/etc/xrdp/xrdp.ini`, section `[Globals]`, j'ai remplacé la ligne `port=3389` par une syntaxe qui précise l'adresse d'écoute (après avoir fait une copie de sauvegarde du fichier) :

```bash
sudo cp /etc/xrdp/xrdp.ini /etc/xrdp/xrdp.ini.bak
sudo sed -i 's|^port=3389$|port=tcp://127.0.0.1:3389|' /etc/xrdp/xrdp.ini
sudo systemctl restart xrdp
ss -tuln | grep 3389
```

Le port est maintenant en écoute sur `127.0.0.1:3389` uniquement. J'avais d'abord essayé la directive `address=`, qui n'a eu aucun effet (section 8.5).

![xrdp à l'écoute sur l'interface locale uniquement](images/rdp-17-ecoute-locale.png)

### 7.3 Vérification : le port n'est plus joignable par le réseau

J'ai testé le port 3389 sur l'adresse réseau du serveur (`192.168.1.30`) :

```bash
nc -vz 192.168.1.30 3389
```

La réponse est `Connection refused`.

![Connexion directe refusée](images/rdp-18-connexion-directe-refusee.png)

Ce test a été lancé depuis le serveur lui-même (l'invite de la capture est `oumy@ErenUbuntu`), vers sa propre adresse réseau. Il montre que plus rien n'écoute sur cette interface. Il ne s'agit pas d'un test depuis un poste distant, mais le résultat est le même : le port n'est plus ouvert sur le réseau.

### 7.4 Création du tunnel et connexion

Sur le Mac, j'ai ouvert un tunnel SSH qui redirige le port local 3390 vers le port 3389 du serveur :

```bash
ssh -L 3390:localhost:3389 oumy@192.168.1.30
```

Le tunnel dure aussi longtemps que cette session SSH reste ouverte : il ne faut ni la fermer ni y taper `exit`. Pour vérifier qu'il écoute sur le Mac, depuis un autre terminal :

```bash
lsof -iTCP:3390 -sTCP:LISTEN
```

![Tunnel SSH ouvert sur le Mac](images/rdp-19-tunnel-ssh.png)

Dans Windows App, le PC est alors configuré avec l'adresse `localhost:3390`. Le chemin devient : Windows App, tunnel SSH chiffré, serveur xrdp. Le bureau s'affiche comme avant. La commande `hostname -I` lancée dans le terminal distant renvoie `192.168.1.30` : `localhost:3390` n'est pas l'adresse de la machine distante mais l'entrée du tunnel sur le Mac, et la commande s'exécute bien sur le serveur.

![Bureau distant via le tunnel SSH](images/rdp-20-bureau-via-tunnel.png)

### 7.5 Vérification du chemin emprunté

Pendant que la session est ouverte, j'ai listé les connexions TCP établies sur le serveur :

```bash
ss -tn | grep 3389
```

![Connexions établies vers xrdp : uniquement des adresses locales](images/rdp-21-preuve-tunnel.png)

Les deux lignes affichées (une pour chaque extrémité de la même connexion) relient `127.0.0.1:3389` et `127.0.0.1:38262`. La connexion arrive donc à xrdp depuis la machine elle-même : c'est le processus `sshd` qui reçoit le trafic chiffré du Mac, le déchiffre et le transmet localement. Avant le tunnel, le journal de xrdp montrait l'adresse du client (`::ffff:192.168.65.1`, section 5) : le contraste confirme le changement de chemin.

Cette protection ne remplace pas les autres mesures du cours : maintenir le système à jour, limiter les tentatives de connexion et surveiller les journaux. L'authentification au niveau réseau (NLA) est une fonction du serveur RDP de Windows ; je ne l'ai pas configurée ici.

## 8. Difficultés rencontrées

Les difficultés 8.2 à 8.4 n'ont pas de capture : je ne les ai pas conservées au moment de l'incident. Elles s'appuient sur les messages d'erreur et les journaux reproduits ci-dessous.

### 8.1 La seconde machine virtuelle ne joint pas le serveur

Au moment de la Partie 3, la VM « Ubuntu 2 » ne parvenait pas à joindre le serveur, alors que le Mac le joignait sans problème. Les deux machines étaient en réseau partagé UTM, dans le même sous-réseau :

| | Adresse (réseau partagé) | Adresse (mode ponté) |
|---|---|---|
| Serveur (`ErenUbuntu`) | `192.168.65.5/24` | `192.168.1.30/24` |
| Client (« Ubuntu 2 ») | `192.168.65.4/24` | `192.168.1.31/24` |

![Configuration réseau du serveur](images/rdp-diag-01-ip-vm1.png)

![Configuration réseau de la VM cliente](images/rdp-diag-02-ip-vm2.png)

Le ping de la VM cliente vers le serveur renvoie `Destination Host Unreachable`, et la table de voisinage montre que la passerelle (`192.168.65.1`) est atteignable alors que l'entrée du serveur est à l'état `FAILED` : la VM cliente n'obtient aucune réponse ARP du serveur. L'adressage étant correct, le blocage se situe au niveau de la couche liaison et non d'un pare-feu.

![Ping en échec et table de voisinage](images/rdp-diag-03-ping-echec.png)

![Observation du trafic ARP sur le serveur](images/rdp-diag-04-tcpdump-arp.png)

Mon interprétation est que ce mode de réseau d'UTM isole les machines virtuelles les unes des autres tout en les laissant joindre le Mac. C'est une hypothèse : je n'ai pas cherché à la confirmer par la documentation d'UTM, mais le correctif l'a validée. J'ai passé les **deux** machines en mode **Bridged (Advanced)** sur l'interface `en0` du Mac : elles se trouvent alors sur le réseau local du Mac, avec de nouvelles adresses.

![Réglage réseau en mode Bridged](images/rdp-diag-05-reseau-bridged.png)

Le ping fonctionne ensuite entre les deux machines.

![Ping réussi après le passage en mode ponté](images/rdp-diag-06-ping-reussi.png)

Cette modification a changé l'adresse du serveur, qu'il a fallu mettre à jour dans Windows App. Elle explique aussi que les captures du début du TP affichent `192.168.65.x` et celles de la suite `192.168.1.x`.

### 8.2 Échec d'authentification

La première tentative de connexion s'est soldée par ce message, dans une fenêtre xrdp avec un bouton OK qui ramenait chaque fois à l'écran de saisie :

```
User does not exist or could not be authenticated
```

Le message disait « request for oumy@ErenUbuntu » : j'avais saisi `oumy@ErenUbuntu` comme nom d'utilisateur, et xrdp cherchait un compte Linux portant ce nom complet, qui n'existe pas. En saisissant `oumy` seul, l'authentification a réussi. Le journal du gestionnaire de sessions (`journalctl -u xrdp-sesman`) le montre :

```
[INFO ] Access permitted for user: oumy
[INFO ] Received sys login status for oumy : logged in
```

### 8.3 Écran noir après l'authentification

L'authentification passait, mais la fenêtre restait noire, avec seulement le curseur. Le journal ci-dessus mentionne une session **reconnectée** (`reconnected session ... display :10.0`) : une session xrdp déjà créée par une tentative précédente était réutilisée à chaque connexion. L'analyse des processus de l'utilisateur et de `~/.xsession-errors` a montré deux problèmes :

1. Une **session GNOME locale** (`gdm-wayland-session`, `gnome-shell`) était ouverte depuis plusieurs heures sur l'écran de la VM, pour le même compte `oumy` que celui utilisé par xrdp. Deux sessions graphiques du même utilisateur entrent en conflit (verrous sur le bus de session, services déjà en cours).
2. Les composants XFCE de la session xrdp cherchaient un compositeur Wayland, alors qu'ils tournaient sur un serveur X :

```
** (xfdesktop:6840): CRITICAL **: Your compositor must support the zwlr_layer_shell_v1 protocol
(xfce4-panel:6838): xfce4-panel-WARNING **: Wayland detected without layer-shell support
```

Ce second problème est le même que l'écran noir du TP VNC : la session hérite de variables d'environnement de la session locale. J'ai donc remplacé le fichier `~/.xsession` par une version qui les neutralise, comme pour `xstartup` dans le TP VNC :

```bash
#!/bin/bash
unset WAYLAND_DISPLAY
unset DBUS_SESSION_BUS_ADDRESS
unset SESSION_MANAGER
export XDG_SESSION_TYPE=x11
export GDK_BACKEND=x11
exec startxfce4
```

J'ai ensuite fermé la session locale de la VM, arrêté le processus du serveur X bloqué (`sudo kill <pid>`) pour obliger xrdp à créer une session neuve, puis relancé la connexion. Le bureau s'est affiché. J'ai appliqué ces trois actions ensemble et je n'ai pas isolé celle qui était déterminante.

L'écran noir est revenu après un redémarrage de la VM, la session locale se rouvrant alors sur l'écran. La règle que j'en retire : pendant les tests RDP, je ne garde pas de session ouverte sur l'écran de la VM, et j'utilise SSH pour taper des commandes sur le serveur. C'est une différence avec le serveur RDP de Windows, qui permet de reprendre ou de verrouiller la session locale sans la fermer.

### 8.4 Erreur 0x704 de Windows App

Après le changement d'adresse du serveur, Windows App a affiché :

```
We couldn't connect to the remote PC. This might be because of a network problem.
Error code: 0x704
```

Ce code est générique : le client signale seulement qu'il n'a pas pu établir la connexion. L'erreur a disparu à l'essai suivant sans que je modifie quoi que ce soit, et je n'ai donc pas pu établir sa cause. Je n'ai pas effectué les tests prévus (ping, test du port 3389, état du service). Une hypothèse plausible est un service encore en cours de redémarrage, mais je ne peux pas le confirmer.

### 8.5 La directive `address=` n'a aucun effet

Pour limiter l'écoute de xrdp à l'interface locale, j'ai d'abord cherché une ligne `address=` dans `/etc/xrdp/xrdp.ini`. Elle n'existait pas ; j'ai donc ajouté `address=127.0.0.1`, et rien n'a changé : le journal de xrdp affichait toujours `listening to port 3389 on 0.0.0.0`. Le début du fichier a montré que ma ligne commençait par `;`, donc commentée. Surtout, les exemples du fichier lui-même indiquent que, dans cette version, l'adresse d'écoute se précise dans la directive `port` (`port=tcp://127.0.0.1:3389`). C'est la syntaxe utilisée en section 7.2.

Au passage, la commande `ss` lancée juste après `systemctl restart xrdp` ne renvoyait rien : le port n'était pas encore ouvert. Il faut attendre une ou deux secondes avant de vérifier.

### 8.6 Tunnel SSH non actif

Lors de mes premiers essais avec `localhost:3390`, le tunnel n'était pas actif : il n'existe que tant que la session SSH qui l'a créé reste ouverte. J'ai aussi lancé une première fois la commande `lsof` sur le serveur au lieu du Mac, ce qui n'affichait rien. Le contrôle correct se fait sur le Mac :

```bash
lsof -iTCP:3390 -sTCP:LISTEN
```

La commande affiche alors le processus `ssh` en écoute sur le port 3390 (`dsc` dans la sortie est le nom que macOS donne à ce numéro de port), en IPv4 et en IPv6.

## 9. Conclusion

Ce TP m'a permis de mettre en place un accès RDP à une machine Ubuntu avec xrdp, de m'y connecter depuis un client macOS (Windows App) puis depuis un client Linux (Remmina), et de le sécuriser avec un tunnel SSH. Le port 3389 n'est plus à l'écoute que sur l'interface locale du serveur : le test de connexion sur l'adresse réseau est refusé, et la connexion établie via le tunnel arrive à xrdp depuis `127.0.0.1`.

Plusieurs points de la démarche du TP VNC se retrouvent ici : l'écran noir dû à un conflit entre la session locale et la session distante, un problème de variables Wayland, et l'isolement du réseau partagé entre mes deux VM, résolu cette fois par le mode ponté. Chaque difficulté m'a obligée à observer les journaux et l'état des processus plutôt qu'à répéter les commandes du sujet.

Les limites de mon travail sont les suivantes. Je n'ai pas testé de serveur RDP Windows, donc les Parties 1 et 2 du sujet (paramètres Windows, règles du pare-feu Defender, groupe « Utilisateurs du Bureau à distance », authentification au niveau réseau) n'ont été traitées que par leurs équivalents sous Ubuntu. La Partie 4 (serveur RDP de VirtualBox) n'a pas été réalisée. Le pare-feu `ufw` est resté inactif, et la protection du port repose uniquement sur la limitation de l'écoute. Enfin, l'erreur 0x704 a disparu sans que j'en connaisse la cause, et mon test de connexion refusée a été lancé depuis le serveur lui-même et non depuis un poste distant.
