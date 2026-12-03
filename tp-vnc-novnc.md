# TP : Configuration et utilisation de VNC et noVNC

| | |
|---|---|
| **Module** | Services Réseaux Avancés (L3 GLSI) |
| **Enseignant** | Dr GUEYE |
| **Établissement** | École Supérieure Polytechnique de Dakar (ESP/UCAD), DGI |
| **Année universitaire** | 2026-2027 |
| **Réalisé par** | [Khadijatou Oumy Traore] (travail individuel) |
| **Date** | 3 décembre 2026 |

> **État du document.** Les parties 1 à 3 du TP (installation du serveur VNC, connexion directe, tunnel SSH) sont réalisées et documentées ci-dessous. La partie noVNC fait l'objet de la section 7 et sera ajoutée dans une prochaine version.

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
*Capture vnc-01 : environnement du serveur VNC.*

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
*Capture vnc-02 : installation de TigerVNC et de XFCE.*

```bash
dpkg -l tigervnc-standalone-server xfce4 xfce4-goodies | grep ^ii
```

![Vérification des paquets installés](images/vnc-03-verification-paquets.png)
*Capture vnc-03 : les trois paquets apparaissent avec l'état `ii` (installés).*

### 3.2 Premier lancement et premiers obstacles

Le sujet demande de lancer `vncserver :1`. Sur ma machine, la commande a été refusée, car un serveur X occupait déjà ce display :

```
A X11 server is already running for display :1 on machine ErenUbuntu.
```

![Conflit sur le display :1](images/vnc-04-conflit-display.png)
*Capture vnc-04 : le display `:1` est déjà utilisé (le socket `X1` existe dans `/tmp/.X11-unix/`).*

J'ai donc utilisé le display `:2` (port 5902). Cette fois le serveur a démarré, puis s'est arrêté de lui-même en quelques secondes : la session par défaut s'est interrompue avec un message `Trace/breakpoint trap`, et la commande `ss -tuln | grep 5902` n'affichait rien.

![Échec de la session par défaut](images/vnc-05-echec-session-defaut.png)
*Capture vnc-05 : le serveur démarre puis quitte (« Session startup … exited too early »).*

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
*Capture vnc-06 : première version du fichier `xstartup`, avec le bit d'exécution.*

### 3.4 Lancement du serveur

```bash
vncserver :2
ss -tuln | grep 5902
```

À la première exécution, le serveur demande un mot de passe d'accès (VNC n'en retient que les huit premiers caractères). Cette fois le serveur reste actif, et le port 5902 apparaît en écoute.

![Serveur VNC lancé et port 5902 en écoute locale](images/vnc-07-lancement-serveur.png)
*Capture vnc-07 : le serveur écoute sur `127.0.0.1:5902` et `[::1]:5902`, c'est-à-dire uniquement en local.*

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
*Capture vnc-08 : après `-localhost no`, le port 5902 est joignable depuis le réseau.*

### 4.2 Connexion avec RealVNC Viewer

J'ai installé RealVNC Viewer sur le Mac, puis saisi l'adresse `192.168.65.5:2` (le client déduit le port 5902 du numéro de display) et le mot de passe VNC.

![Connexion avec RealVNC Viewer](images/vnc-09-connexion-client.png)
*Capture vnc-09 : RealVNC Viewer configuré pour joindre le serveur sur le display 2.*

La connexion s'est établie, mais la fenêtre est restée entièrement noire.

![Écran noir dans RealVNC Viewer](images/vnc-10a-ecran-noir.png)
*Capture vnc-10a : connexion établie, mais aucun bureau affiché.*

Ce problème est le plus long à résoudre du TP ; la démarche est détaillée en section 6.4. Une fois le fichier `xstartup` corrigé, le bureau XFCE de la machine distante s'affiche :

![Bureau XFCE distant affiché sur le Mac](images/vnc-10-bureau-distant.png)
*Capture vnc-10 : bureau XFCE de `ErenUbuntu` affiché dans RealVNC Viewer.*

### 4.3 Test d'interaction

Pour vérifier que la prise de contrôle est effective, j'ai ouvert un terminal dans le bureau distant (commande `hostname -I`) ainsi que le gestionnaire de fichiers.

![Terminal et gestionnaire de fichiers dans la session distante](images/vnc-11-test-interaction.png)
*Capture vnc-11 : le clavier et la souris du Mac pilotent bien la session distante.*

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
*Capture vnc-12 : seul `127.0.0.1:5902` (et `[::1]:5902`) est en écoute.*

![Service SSH actif, port 22 en écoute](images/vnc-13-ssh-actif.png)
*Capture vnc-13 : le service `ssh` est actif et écoute sur le port 22.*

### 5.3 Création du tunnel

Depuis le terminal du Mac :

```bash
ssh -L 5902:localhost:5902 oumy@192.168.65.5
```

L'option `-L` redirige un port local : le port 5902 **du Mac** est relié, à travers la session SSH, au port `localhost:5902` **tel que le serveur le voit**. Le sujet utilise 5901 ; j'ai gardé 5902 pour rester cohérent avec mon display `:2`. Le terminal doit rester ouvert tant que le tunnel est utilisé.

![Établissement du tunnel SSH](images/vnc-14-tunnel-ssh.png)
*Capture vnc-14 : ouverture de la session SSH avec redirection de port.*

### 5.4 Connexion VNC à travers le tunnel

Dans RealVNC Viewer, l'adresse n'est plus celle du serveur mais `localhost:5902`. RealVNC affiche alors un avertissement « Unencrypted connection ». Il est normal : le client ne voit que la partie locale de la liaison (Mac vers `localhost`), qu'il ne peut pas savoir chiffrée. Le chiffrement est assuré en amont par SSH.

![Avertissement RealVNC lors de la connexion par le tunnel](images/vnc-15-connexion-via-tunnel.png)
*Capture vnc-15 : connexion à `localhost:5902` et avertissement de RealVNC.*

![Bureau distant affiché à travers le tunnel](images/vnc-16-bureau-via-tunnel.png)
*Capture vnc-16 : le bureau XFCE s'affiche, la connexion passe par le tunnel.*

### 5.5 Vérification du chiffrement

Le sujet propose de consulter les journaux SSH du serveur ou d'analyser le trafic. J'ai retenu deux journaux, complétés par une observation côté Mac. Sur Ubuntu récent, `/var/log/auth.log` n'existe plus par défaut ; les messages de `sshd` se lisent avec `journalctl`.

```bash
sudo journalctl -u ssh --since "1 hour ago" --no-pager | grep -E "Accepted|session opened"
```

La sortie contient la ligne `Accepted password for oumy from 192.168.65.1 …` : une session SSH a bien été ouverte depuis le Mac.

![Journal SSH du serveur](images/vnc-17-journal-ssh.png)
*Capture vnc-17 : connexion SSH acceptée depuis le Mac.*

```bash
grep "Accepted" ~/.config/tigervnc/ErenUbuntu:2.log | tail -n 3
```

Les dernières connexions reçues par le serveur VNC proviennent de `127.0.0.1`. Pendant la connexion directe de la partie 2, ce même journal affichait l'adresse du Mac (`192.168.65.1`). VNC ne reçoit donc plus rien du réseau : tout lui parvient du relais local de `sshd`.

![Journal du serveur VNC : connexions locales](images/vnc-18-journal-vnc.png)
*Capture vnc-18 : les connexions viennent de `127.0.0.1`.*

Ces deux journaux se complètent. Le journal VNC seul ne prouverait rien, puisque l'option `-localhost yes` impose déjà une source locale ; c'est le rapprochement avec la session SSH acceptée qui établit que le trafic passe par le tunnel. Enfin, sur le Mac, la commande `lsof -nP -iTCP:5902 -sTCP:LISTEN` montre que le port 5902 est tenu par le processus `ssh`, l'entrée du tunnel.

![Entrée du tunnel côté Mac](images/vnc-19-tunnel-cote-mac.png)
*Capture vnc-19 : le processus `ssh` écoute sur le port 5902 du Mac.*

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
   *Capture vnc-10b : essai non concluant, la composition est à `false` mais l'écran reste noir.*

3. **Seconde hypothèse : session Wayland.** Des messages d'erreur ont orienté vers Wayland : `xfdesktop` signalait que « le compositeur Wayland ne supporte pas le protocole Layer Shell », et le démon de notifications de XFCE affichait un message équivalent dans la session de la VM, pas dans la session VNC. Autrement dit, des composants de XFCE cherchaient à se connecter à la session Wayland de la VM au lieu de l'écran virtuel `:2`. L'environnement du gestionnaire de services utilisateur contient bien `WAYLAND_DISPLAY=wayland-0`, hérité de la session GNOME qui a lancé `vncserver`.

   ![Processus XFCE et variables d'environnement après correction](images/vnc-10c-diagnostic-wayland.png)
   *Capture vnc-10c : les cinq composants XFCE tournent ; `WAYLAND_DISPLAY` reste défini dans l'environnement systemd de la session GNOME.*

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
   *Capture vnc-10d : `xstartup` final.*

   Après un redémarrage du serveur, `xfwm4`, `xfdesktop`, `xfsettingsd`, `xfce4-panel` et `xfce4-notifyd` tournent et le bureau s'affiche. Je n'ai pas isolé laquelle de ces variables était déterminante ; mon interprétation, cohérente avec les messages d'erreur, est que les composants GTK de XFCE retrouvaient la session Wayland de la VM et qu'imposer le backend X11 les a ramenés sur l'écran virtuel.

### 6.5 Machine virtuelle cliente isolée

Les deux machines virtuelles étaient en réseau partagé, mais la seconde obtenait « Destination Host Unreachable » en tentant de joindre la première, alors que le Mac joignait la première sans problème. L'échec venait de la seconde machine elle-même (résolution ARP impossible), donc d'un isolement entre machines virtuelles de ce mode réseau, et non d'un pare-feu. Pour ce TP, le Mac a suffi comme client ; ce point devra être traité pour la partie du TP où une machine Linux sert de client.

## 7. noVNC

*Section à compléter : installation de noVNC et de websockify, accès par navigateur, tunnel SSH, réponses aux questions de réflexion.*
