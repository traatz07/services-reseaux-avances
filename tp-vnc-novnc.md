# TP : Configuration et utilisation de VNC et noVNC

| | |
|---|---|
| **Module** | Services Réseaux Avancés (L3 GLSI) |
| **Enseignant** | Dr GUEYE |
| **Établissement** | École Supérieure Polytechnique de Dakar (ESP/UCAD), DGI |
| **Année universitaire** | 2026-2027 |
| **Réalisé par** | [Khadijatou Oumy Traore] (travail individuel) |
| **Date** | 3 décembre 2026 |


---

## 1. Introduction

VNC (*Virtual Network Computing*) permet de prendre le contrôle graphique d'une machine distante. Il repose sur le protocole RFB (*Remote Framebuffer*) : le serveur transmet au client le contenu de son affichage, sous forme de zones d'image compressées, et le client renvoie les événements du clavier et de la souris. Le port d'écoute suit la règle **5900 + numéro de display** : le display `:1` correspond au port 5901, le display `:2` au port 5902.

Le chiffrement natif de ce protocole est faible, voire inexistant selon les implémentations. Une connexion VNC directe ne doit donc pas traverser un réseau non maîtrisé, ce qui justifie le recours à un tunnel SSH dans la dernière partie.

L'objectif du TP est de configurer un serveur VNC (TigerVNC) sur une machine Linux, de s'y connecter depuis une machine cliente, puis de sécuriser la connexion avec un tunnel SSH.

## 2. Environnement de travail

| Élément | Valeur |
|---|---|
| Serveur VNC | VM Ubuntu 25.10 (aarch64), nom d'hôte `ErenUbuntu`, créée avec UTM |
| Adresse du serveur | `192.168.65.5` (réseau partagé UTM) |
| Client VNC | MacBook Pro M1 (macOS), RealVNC Viewer |
| Utilisateur sur le serveur | `oumy` (compte standard, sans connexion en root) |
| Serveur VNC | TigerVNC, environnement de bureau XFCE |

Avant de commencer, j'ai vérifié que le Mac joignait bien le serveur (`ping -c 3 192.168.65.5`, trois réponses reçues). Les caractéristiques du serveur ont été relevées avec :

```bash
lsb_release -d; uname -m; hostname -I
```

![Environnement du serveur : version d'Ubuntu, architecture et adresses IP](images/vnc-01-environnement.png)

**Écarts avec le sujet.** Le sujet a été rédigé pour une machine sous Ubuntu 20.04 utilisée en root, avec le display `:1`. Mon environnement m'a conduit à quatre adaptations, expliquées plus loin :

| Sujet | Ce que j'ai fait | Raison |
|---|---|---|
| Display `:1`, port 5901 | Display `:2`, port 5902 | Le display `:1` était déjà occupé (section 6.2) |
| Fichier `~/.vnc/xstartup` | `~/.config/tigervnc/xstartup` | Emplacement utilisé par la version de TigerVNC installée |
| `startxfce4 &` | `exec startxfce4` et variables X11 | Session XFCE instable sinon (sections 6.3 et 6.4) |
| `/var/log/auth.log` | `journalctl -u ssh` | Ce fichier n'existe pas par défaut sur cette version d'Ubuntu |

Une seconde machine virtuelle devait au départ servir de client. En réseau partagé UTM, elle ne parvenait pas à joindre la première (section 6.5), et c'est donc le Mac qui a joué le rôle de client.

## 3. Partie 1 : installation et configuration du serveur VNC

### 3.1 Installation des paquets

J'ai commencé par `apt update`, qui a abouti (89 paquets pouvaient être mis à jour). La mise à jour complète avec `apt upgrade` s'est bloquée à cause de la lenteur de la connexion (section 6.1), et je ne l'ai pas menée à terme, car elle n'est pas nécessaire au fonctionnement de VNC. J'ai ensuite installé le serveur, l'environnement XFCE et le paquet `dbus-x11`, qui évite que la session XFCE ne démarre pas sous VNC :

```bash
sudo apt -o Acquire::ForceIPv4=true install tigervnc-standalone-server tigervnc-common xfce4 xfce4-goodies dbus-x11 -y
```

La sortie de l'installation est très longue : la capture montre la commande, et une seconde capture vérifie que les paquets sont bien installés.

![Commande d'installation de TigerVNC et XFCE](images/vnc-02-installation.png)

```bash
dpkg -l tigervnc-standalone-server xfce4 xfce4-goodies | grep ^ii
```

![Vérification des paquets installés](images/vnc-03-verification-paquets.png)

### 3.2 Premier lancement et premiers obstacles

Le sujet demande de lancer `vncserver :1`. Sur ma machine, la commande a été refusée, car un serveur X occupait déjà ce display :

```
A X11 server is already running for display :1 on machine ErenUbuntu.
```

![Conflit sur le display :1](images/vnc-04-conflit-display.png)

J'ai donc utilisé le display `:2` (port 5902). Cette fois le serveur a démarré, puis s'est arrêté de lui-même en quelques secondes : la session par défaut s'est interrompue avec un message `Trace/breakpoint trap`, et la commande `ss -tuln | grep 5902` n'affichait rien.

![Échec de la session par défaut](images/vnc-05-echec-session-defaut.png)

La cause de cet arrêt est détaillée en section 6.3. Il fallait indiquer explicitement à TigerVNC quel bureau lancer, ce que fait le fichier `xstartup`.

### 3.3 Configuration de `xstartup`

La version de TigerVNC installée range sa configuration dans `~/.config/tigervnc/` (le fichier du mot de passe s'y trouve aussi), et non dans `~/.vnc/` comme l'indique le sujet. J'ai créé le fichier à cet endroit, d'abord dans une version proche du sujet :

```bash
#!/bin/bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
exec startxfce4
```

Je l'ai ensuite rendu exécutable avec `chmod +x ~/.config/tigervnc/xstartup`. La différence avec le sujet porte sur la dernière ligne : `exec startxfce4` remplace `startxfce4 &`. Avec le `&`, le script se termine immédiatement et le serveur considère que la session est finie ; avec `exec`, le script est remplacé par la session XFCE et vit aussi longtemps qu'elle.

![Fichier xstartup et ses droits](images/vnc-06-xstartup.png)

### 3.4 Lancement du serveur

```bash
vncserver :2
ss -tuln | grep 5902
```

À la première exécution, le serveur demande un mot de passe d'accès (VNC n'en retient que les huit premiers caractères). Cette fois le serveur reste actif, et le port 5902 apparaît en écoute.

![Serveur VNC lancé et port 5902 en écoute locale](images/vnc-07-lancement-serveur.png)

## 4. Partie 2 : connexion directe depuis la machine cliente

### 4.1 Ouvrir le serveur au réseau

La capture précédente montre un point important : par défaut, TigerVNC n'écoute que sur l'interface locale. Le Mac ne peut donc pas se connecter à `192.168.65.5:5902`. Pour réaliser la connexion directe demandée par le sujet (avant la sécurisation par tunnel), j'ai relancé le serveur en l'autorisant à écouter sur toutes les interfaces :

```bash
vncserver -kill :2
vncserver -localhost no :2
ss -tuln | grep 5902
```

Le port est alors en écoute sur `0.0.0.0:5902`.

![Serveur VNC à l'écoute sur toutes les interfaces](images/vnc-08-ecoute-reseau.png)

### 4.2 Connexion avec RealVNC Viewer

J'ai installé RealVNC Viewer sur le Mac, puis saisi l'adresse `192.168.65.5:2` (le client déduit le port 5902 du numéro de display) et le mot de passe VNC.

![Connexion avec RealVNC Viewer](images/vnc-09-connexion-client.png)

La connexion s'est établie, mais la fenêtre est restée entièrement noire.

![Écran noir dans RealVNC Viewer](images/vnc-10a-ecran-noir.png)

Ce problème est le plus long à résoudre du TP ; la démarche est détaillée en section 6.4. Une fois le fichier `xstartup` corrigé, le bureau XFCE de la machine distante s'affiche :

![Bureau XFCE distant affiché sur le Mac](images/vnc-10-bureau-distant.png)

### 4.3 Test d'interaction

Pour vérifier que la prise de contrôle est effective, j'ai ouvert un terminal dans le bureau distant (commande `hostname -I`) ainsi que le gestionnaire de fichiers.

![Terminal et gestionnaire de fichiers dans la session distante](images/vnc-11-test-interaction.png)

## 5. Partie 3 : sécurisation par tunnel SSH

### 5.1 Principe

Dans la connexion directe précédente, tout ce qui passe entre le Mac et le serveur (écran, frappes au clavier) circule avec le faible niveau de protection de VNC. Un tunnel SSH enferme ce trafic dans une session chiffrée. Le serveur VNC n'a alors plus besoin d'être joignable depuis le réseau : il ne doit écouter qu'en local, et seul SSH (port 22) reste exposé.

### 5.2 Préparation du serveur

Je suis donc revenu à une écoute locale uniquement et j'ai contrôlé que le service SSH était actif :

```bash
systemctl is-active ssh
vncserver -kill :2
vncserver -localhost yes :2
ss -tuln | grep 5902
```

![Serveur VNC de nouveau en écoute locale](images/vnc-12-vnc-ecoute-locale.png)

![Service SSH actif, port 22 en écoute](images/vnc-13-ssh-actif.png)

### 5.3 Création du tunnel

Depuis le terminal du Mac :

```bash
ssh -L 5902:localhost:5902 oumy@192.168.65.5
```

L'option `-L` redirige un port local : le port 5902 **du Mac** est relié, à travers la session SSH, au port `localhost:5902` **tel que le serveur le voit**. Le sujet utilise 5901 ; j'ai gardé 5902 pour rester cohérent avec mon display `:2`. Le terminal doit rester ouvert tant que le tunnel est utilisé.

![Établissement du tunnel SSH](images/vnc-14-tunnel-ssh.png)

### 5.4 Connexion VNC à travers le tunnel

Dans RealVNC Viewer, l'adresse n'est plus celle du serveur mais `localhost:5902`. RealVNC affiche alors un avertissement « Unencrypted connection ». Il est normal : le client ne voit que la partie locale de la liaison (Mac vers `localhost`), qu'il ne peut pas savoir chiffrée. Le chiffrement est assuré en amont par SSH.

![Avertissement RealVNC lors de la connexion par le tunnel](images/vnc-15-connexion-via-tunnel.png)

![Bureau distant affiché à travers le tunnel](images/vnc-16-bureau-via-tunnel.png)

### 5.5 Vérification du chiffrement

Le sujet propose de consulter les journaux SSH du serveur ou d'analyser le trafic. J'ai retenu deux journaux, complétés par une observation côté Mac. Sur Ubuntu récent, `/var/log/auth.log` n'existe plus par défaut ; les messages de `sshd` se lisent avec `journalctl`.

```bash
sudo journalctl -u ssh --since "1 hour ago" --no-pager | grep -E "Accepted|session opened"
```

La sortie contient la ligne `Accepted password for oumy from 192.168.65.1 …` : une session SSH a bien été ouverte depuis le Mac.

![Journal SSH du serveur](images/vnc-17-journal-ssh.png)

```bash
grep "Accepted" ~/.config/tigervnc/ErenUbuntu:2.log | tail -n 3
```

Les dernières connexions reçues par le serveur VNC proviennent de `127.0.0.1`. Pendant la connexion directe de la partie 2, ce même journal affichait l'adresse du Mac (`192.168.65.1`). VNC ne reçoit donc plus rien du réseau : tout lui parvient du relais local de `sshd`.

![Journal du serveur VNC : connexions locales](images/vnc-18-journal-vnc.png)

Ces deux journaux se complètent. Le journal VNC seul ne prouverait rien, puisque l'option `-localhost yes` impose déjà une source locale ; c'est le rapprochement avec la session SSH acceptée qui établit que le trafic passe par le tunnel. Enfin, sur le Mac, la commande `lsof -nP -iTCP:5902 -sTCP:LISTEN` montre que le port 5902 est tenu par le processus `ssh`, l'entrée du tunnel.

![Entrée du tunnel côté Mac](images/vnc-19-tunnel-cote-mac.png)

Je n'ai pas réalisé d'analyse de trafic réseau (capture de paquets), que le sujet propose comme alternative.

## 6. Difficultés rencontrées

### 6.1 Mise à jour des paquets bloquée

`apt upgrade` est resté à 0 % pendant une dizaine de minutes, et la machine virtuelle a fini par se figer, ce qui a obligé à la redémarrer. Un `ping` vers `ports.ubuntu.com` a montré des temps de réponse très variables (de 98 ms à plus d'une seconde), signe d'une connexion instable. J'ai relancé `apt update` en forçant IPv4 (`-o Acquire::ForceIPv4=true`), vérifié l'état des paquets avec `dpkg --configure -a`, puis installé directement les paquets nécessaires sans passer par la mise à jour complète.

### 6.2 Display `:1` déjà occupé

Le sujet suppose que le display `:1` est libre. Sur ma machine, le répertoire `/tmp/.X11-unix/` contenait déjà les sockets `X0` et `X1`, et la session graphique d'Ubuntu utilise Xwayland. Plutôt que d'interférer avec une session existante, j'ai pris le display suivant. Cela décale le port à 5902 (5900 + 2), valeur utilisée pour toute la suite.

### 6.3 Session par défaut qui s'arrête immédiatement

Au premier lancement sur `:2`, le journal indiquait `Trace/breakpoint trap` puis « Session startup … exited too early ». Sans fichier `xstartup`, TigerVNC utilise une session par défaut qui tente vraisemblablement de démarrer le bureau GNOME, incompatible avec un serveur X virtuel. La solution a été de fournir mon propre `xstartup` lançant XFCE (section 3.3). Je n'ai pas cherché à identifier plus précisément la cause du plantage de la session par défaut.

### 6.4 Écran noir dans RealVNC

C'est le problème le plus long. La connexion réussissait (authentification acceptée, journaux sans erreur), mais seule une fenêtre noire s'affichait. J'ai procédé par élimination :

1. **Contrôle des processus.** `ps` montrait que `xfce4-session`, `xfce4-panel` et `xfce4-power-manager` tournaient, mais pas `xfwm4` (gestionnaire de fenêtres) ni `xfdesktop` (fond d'écran et icônes). Sans ces deux composants, il n'y a rien à afficher.
2. **Première hypothèse : la composition graphique.** Lancé à la main, `xfwm4` signalait `failed to load driver: virtio_gpu`, c'est-à-dire l'absence d'accélération 3D dans la machine virtuelle. J'ai désactivé la composition (`xfconf-query -c xfwm4 -p /general/use_compositing -s false`). Cela n'a pas suffi : l'écran restait noir. Cette piste n'était donc pas la cause principale.

   ![Composition de xfwm4 désactivée](images/vnc-10b-correctif-composition.png)

3. **Seconde hypothèse : session Wayland.** Des messages d'erreur ont orienté vers Wayland : `xfdesktop` signalait que « le compositeur Wayland ne supporte pas le protocole Layer Shell », et le démon de notifications de XFCE affichait un message équivalent dans la session de la VM, pas dans la session VNC. Autrement dit, des composants de XFCE cherchaient à se connecter à la session Wayland de la VM au lieu de l'écran virtuel `:2`. L'environnement du gestionnaire de services utilisateur contient bien `WAYLAND_DISPLAY=wayland-0`, hérité de la session GNOME qui a lancé `vncserver`.

   ![Processus XFCE et variables d'environnement après correction](images/vnc-10c-diagnostic-wayland.png)

4. **Correction.** J'ai complété `xstartup` pour forcer XFCE à travailler sous X11 :

   ```bash
   #!/bin/bash
   unset SESSION_MANAGER
   unset DBUS_SESSION_BUS_ADDRESS
   unset WAYLAND_DISPLAY
   export XDG_SESSION_TYPE=x11
   export GDK_BACKEND=x11
   [ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
   exec startxfce4
   ```

   ![Version finale du fichier xstartup](images/vnc-10d-xstartup-corrige.png)

   Après un redémarrage du serveur, `xfwm4`, `xfdesktop`, `xfsettingsd`, `xfce4-panel` et `xfce4-notifyd` tournent et le bureau s'affiche. Je n'ai pas isolé laquelle de ces variables était déterminante ; mon interprétation, cohérente avec les messages d'erreur, est que les composants GTK de XFCE retrouvaient la session Wayland de la VM et qu'imposer le backend X11 les a ramenés sur l'écran virtuel.

### 6.5 Machine virtuelle cliente isolée

Les deux machines virtuelles étaient en réseau partagé, mais la seconde obtenait « Destination Host Unreachable » en tentant de joindre la première, alors que le Mac joignait la première sans problème. L'échec venait de la seconde machine elle-même (résolution ARP impossible), donc d'un isolement entre machines virtuelles de ce mode réseau, et non d'un pare-feu. Pour ce TP, le Mac a suffi comme client ; ce point devra être traité pour la partie du TP où une machine Linux sert de client.

## 7. noVNC : accès au bureau distant depuis un navigateur

### 7.1 Principe et architecture

noVNC est un client VNC écrit en HTML5 et JavaScript : il s'exécute dans le navigateur, sans logiciel à installer sur la machine cliente. Il ne remplace pas le serveur VNC, qui reste TigerVNC. Un navigateur ne sait pas ouvrir de connexion TCP brute ; il ne parle que HTTP et WebSocket. Or le protocole RFB de VNC circule sur du TCP brut. Il faut donc un intermédiaire, `websockify`, qui reçoit les connexions WebSocket du navigateur et les retransmet en TCP vers le serveur VNC. Dans mon montage, `websockify` joue aussi le rôle de serveur web : il distribue les fichiers de noVNC.

| Composant | Rôle | Port |
|---|---|---|
| TigerVNC | Serveur VNC (display `:2`) | 5902 (local uniquement) |
| websockify | Pont WebSocket vers TCP, et serveur des fichiers de noVNC | 6080 |
| noVNC | Interface dans le navigateur du Mac | |

### 7.2 Installation

Le sujet propose de cloner le dépôt de noVNC depuis GitHub et d'installer `websockify` avec `pip`. Sur une version récente d'Ubuntu, `pip` est configuré pour refuser les installations globales, car l'environnement Python est géré par `apt` (norme PEP 668). Je n'ai pas testé `pip` ; j'ai suivi l'alternative donnée dans le cours, l'installation par `apt`, plus simple :

```bash
sudo apt -o Acquire::ForceIPv4=true install novnc websockify -y
```

![Installation de noVNC et websockify](images/novnc-01-installation.png)

J'ai vérifié la présence de la page `vnc.html` dans `/usr/share/novnc/` et de l'exécutable `websockify` :

```bash
ls /usr/share/novnc/ | head
which websockify
```

![Fichiers de noVNC et chemin de websockify](images/novnc-02-verification.png)

### 7.3 Lancement et accès direct par le navigateur

Le serveur VNC de la partie 3 tourne toujours, en écoute locale sur le port 5902. Je lance `websockify` en lui indiquant le dossier de noVNC, son port d'écoute (6080) et la destination :

```bash
websockify --web=/usr/share/novnc/ 6080 localhost:5902
```

Le sujet vise le port 5901 et utilise le script `novnc_proxy` du dépôt cloné ; j'ai gardé 5902, qui correspond à mon display, et lancé `websockify` directement comme dans le cours. La sortie indique qu'il écoute sur le port 6080 et redirige vers `localhost:5902`. Elle précise aussi « No SSL/TLS support » : aucun certificat n'est configuré, donc les échanges avec le navigateur ne seront pas chiffrés.

![Lancement de websockify](images/novnc-03-lancement-websockify.png)

Comme `websockify` se connecte à VNC depuis la machine elle-même, le serveur VNC n'a pas besoin d'être ouvert au réseau : seul le port 6080 est exposé.

Depuis le Mac, j'ai ouvert dans le navigateur :

```
http://192.168.65.5:6080/vnc.html?host=192.168.65.5&port=6080
```

La page de noVNC s'affiche avec un bouton « Connecter ».

![Page de connexion de noVNC](images/novnc-04-page-connexion.png)

Après avoir cliqué et saisi le mot de passe VNC, le bureau XFCE de la machine distante apparaît dans l'onglet du navigateur.

![Bureau distant affiché dans le navigateur](images/novnc-05-bureau-distant.png)

J'ai ouvert un terminal dans cette session et lancé `hostname -I`, pour vérifier que le clavier et la souris agissent bien sur la machine distante.

![Test d'interaction dans noVNC](images/novnc-06-test-interaction.png)

La première ligne de connexion du journal de `websockify` provient de `192.168.65.1`, c'est-à-dire du Mac, et mentionne `Plain non-SSL (ws://)` : la connexion WebSocket n'est pas chiffrée.

### 7.4 Sécurisation par tunnel SSH

Pour chiffrer cet accès, je crée un tunnel SSH. Contrairement à la partie 3, le tunnel ne vise plus le port de VNC mais celui de `websockify`, c'est-à-dire le port 6080 :

```bash
ssh -L 6080:localhost:6080 oumy@192.168.65.5
```

![Création du tunnel SSH vers le port 6080](images/novnc-07-tunnel-ssh.png)

Le navigateur se connecte alors à `http://localhost:6080/vnc.html`. La page et la session VNC passent par le tunnel, et le bureau s'affiche comme avant.

![Bureau distant dans le navigateur, à travers le tunnel](images/novnc-08-bureau-via-tunnel.png)

Le journal de `websockify` confirme le changement de chemin. La première connexion (03:41) venait de `192.168.65.1`, l'adresse du Mac. Celle de 03:50 vient de `127.0.0.1` : `websockify` reçoit désormais la connexion du relais local de `sshd`, et non plus directement du réseau.

![Journal de websockify : connexions depuis le Mac puis depuis 127.0.0.1](images/novnc-09-journal-websockify.png)

Le message `Plain non-SSL (ws://)` reste affiché dans les deux cas : `websockify` ne chiffre rien lui-même. C'est le tunnel SSH qui protège la liaison entre le Mac et le serveur. Pour une exposition réelle, le cours indique l'autre solution : placer `websockify` derrière un reverse proxy qui gère TLS (`wss://`).

### 7.5 Stabilité du service après redémarrage

Le sujet demande de redémarrer la machine pour voir si VNC et noVNC se relancent automatiquement. Après un `sudo reboot`, aucun processus n'écoute sur les ports 5902 et 6080, alors que le service SSH est actif :

```bash
ss -tuln | grep -E ':(5902|6080) '
systemctl is-active ssh
```

![Après redémarrage : ni VNC ni noVNC, SSH actif](images/novnc-10-apres-redemarrage.png)

Ce résultat est cohérent : j'ai lancé `vncserver` et `websockify` à la main, alors que SSH est un service systemd activé au démarrage. Pour obtenir le même comportement avec VNC et noVNC, il faudrait écrire des unités systemd, ce que je n'ai pas fait car le sujet ne le demande pas.

### 7.6 Questions de réflexion

**Quelle est l'utilité de websockify dans l'architecture de noVNC ?**
Un navigateur ne peut communiquer qu'en HTTP et en WebSocket, alors que le serveur VNC parle RFB sur du TCP brut. `websockify` fait la traduction entre les deux : il accepte la connexion WebSocket du navigateur et ouvre une connexion TCP vers le serveur VNC. Sans lui, noVNC ne pourrait pas atteindre le serveur. Dans mon montage, il distribue en plus les fichiers de noVNC.

**Quelles sont les différences entre noVNC et les autres clients VNC standards ?**
Un client standard (RealVNC Viewer, TigerVNC Viewer) est une application installée sur la machine cliente, qui parle RFB directement en TCP. noVNC est un client qui s'exécute dans le navigateur, et il lui faut un pont comme `websockify`. Dans les deux cas, un serveur VNC reste nécessaire côté machine distante ; noVNC n'est qu'une autre façon de s'y connecter.

**Quels sont les avantages et les inconvénients de noVNC par rapport à une application VNC native ?**
Son principal avantage est de ne rien demander au poste client : un navigateur suffit, sur n'importe quel système, et un seul port web (6080) est à ouvrir. C'est pourquoi on le trouve dans les consoles de machines virtuelles (Proxmox, OpenStack). Ses inconvénients sont un composant supplémentaire à installer et à protéger (`websockify`), l'absence de chiffrement par défaut (la connexion `ws://` observée plus haut), et des performances et fonctionnalités généralement plus limitées qu'un client natif, car tout dépend du navigateur.

## 8. Conclusion

Ce TP m'a permis de mettre en place un accès graphique distant avec TigerVNC et XFCE, de m'y connecter avec un client natif (RealVNC) puis avec un navigateur (noVNC). Les deux connexions directes fonctionnent, mais ni l'une ni l'autre n'est chiffrée : le journal de `websockify` l'affiche explicitement (`ws://`) et RealVNC avertit lui aussi d'une connexion non chiffrée. Le tunnel SSH répond à ce problème : le serveur VNC n'écoute plus qu'en local, et les journaux de SSH, de VNC et de `websockify` montrent que le trafic arrive désormais par le relais local de `sshd`.

La partie la plus formatrice a été l'écran noir. Elle m'a obligé à observer l'état réel des processus et des journaux plutôt qu'à suivre le sujet à la lettre, et à tester des hypothèses, dont l'une (la composition graphique) s'est révélée fausse. Quelques limites subsistent : les services démarrent à la main et pas automatiquement, la seconde machine virtuelle n'a pas pu servir de client en raison de l'isolement du réseau partagé, et je n'ai pas fait d'analyse de paquets pour vérifier le chiffrement, me limitant aux journaux.
