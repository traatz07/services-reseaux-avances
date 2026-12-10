# TP — Déploiement et pilotage d'un serveur DHCP Kea

**Module :** Services Réseaux Avancés — L3 GLSI/DGI, ESP
**Enseignant :** Dr Gueye
**Auteure :** Oumy
**Date :** 10 décembre 2026

---

## 1. Objectif et environnement

Le TP demande de déployer un serveur DHCP avec Kea, de configurer un sous-réseau avec un pool d'adresses et une réservation par adresse MAC, d'observer le cycle DORA avec Wireshark, de vérifier que le poste réservé reçoit toujours la même adresse, puis de basculer le stockage des baux vers MySQL et d'interroger ces baux par l'API REST.

| Élément | Valeur |
|---|---|
| Machine hôte | MacBook Pro M1 (macOS) |
| Virtualisation | UTM, Apple Virtualization (arm64) |
| VM1 (serveur) | `ErenUbuntu`, Ubuntu 25.10, interface `enp0s1` |
| VM2 (client) | Ubuntu, interface `enp0s1` |
| Kea | 2.6.3 (`kea-dhcp4-server`, `kea-admin`, `kea-ctrl-agent`) |
| Base de données | MySQL 8.4.10 (schéma Kea 22.2) |
| Analyse du trafic | `tcpdump` sur VM1, Wireshark 5.0.0 sur le Mac |

---

## 2. Mise en place du réseau de test

### 2.1 État initial

Les deux VM utilisent le mode « réseau partagé » d'UTM. Elles sont sur le sous-réseau `192.168.65.0/24`, dont la passerelle `192.168.65.1` est aussi le serveur DHCP de macOS.

![dhcp-01](images/dhcp-01.png)

![dhcp-02](images/dhcp-02.png)

Ce réseau pose deux problèmes pour le TP :

1. Un second serveur DHCP (Kea) sur le même réseau entrerait en concurrence avec celui de macOS : le client prendrait la première offre reçue, et la démonstration de la réservation ne serait pas fiable.
2. Un ping de VM2 vers VM1 échoue : le réseau partagé d'UTM isole les VM l'une de l'autre.

![dhcp-03](images/dhcp-03.png)

### 2.2 Solution : un tunnel VXLAN sur Tailscale

Pour obtenir un réseau où Kea est le seul serveur DHCP, un tunnel VXLAN (interface `vxdhcp`) a été créé entre VM1 et VM2. Comme les VM ne se voient pas directement, le tunnel passe par les adresses Tailscale de chaque VM.

| Machine | Adresse Tailscale | Rôle sur `vxdhcp` |
|---|---|---|
| VM1 | `100.78.111.26` | serveur, `192.168.100.1/24` |
| VM2 | `100.111.238.81` | client, adresse attribuée par Kea |

Vérification de la liaison Tailscale depuis VM2 :

![dhcp-04](images/dhcp-04.png)

Création du tunnel sur VM1 :

```bash
sudo ip link add vxdhcp type vxlan id 100 local 100.78.111.26 remote 100.111.238.81 dstport 4789 dev tailscale0
sudo ip link set vxdhcp up
sudo ip addr add 192.168.100.1/24 dev vxdhcp
```

![dhcp-05](images/dhcp-05.png)

Création du tunnel sur VM2, avec une MAC fixée à la main pour pouvoir la réserver ensuite :

```bash
sudo ip link add vxdhcp type vxlan id 100 local 100.111.238.81 remote 100.78.111.26 dstport 4789 dev tailscale0
sudo ip link set vxdhcp address 02:00:00:00:00:02
sudo ip link set vxdhcp up
```

Un ping de test avec une adresse temporaire (`192.168.100.99`, retirée ensuite) confirme que le tunnel fonctionne :

![dhcp-06](images/dhcp-06.png)

---

## 3. Étape 1 — Installation de Kea et configuration

### 3.1 Résolution d'un problème de DNS

L'installation de Kea échoue d'abord, car VM1 ne résout pas le nom `ports.ubuntu.com`.

![dhcp-07](images/dhcp-07.png)

Le diagnostic montre que l'accès à Internet fonctionne (ping de `8.8.8.8`) mais que le fichier `/etc/resolv.conf` a été écrit par Tailscale et pointe vers `100.100.100.100`, qui ne résout pas les noms externes.

![dhcp-08](images/dhcp-08.png)

Correction : Tailscale n'est plus autorisé à gérer le DNS et un serveur DNS est indiqué à la main.

```bash
sudo tailscale set --accept-dns=false
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
```

![dhcp-09](images/dhcp-09.png)

### 3.2 Installation

```bash
sudo apt update
sudo apt install -y kea-dhcp4-server
kea-dhcp4 -V
```

![dhcp-10](images/dhcp-10.png)

La version installée est la 2.6.3, avec les backends MySQL, PostgreSQL et Memfile.

### 3.3 Configuration

Le fichier d'origine est sauvegardé (`kea-dhcp4.conf.bak`), puis remplacé par une configuration adaptée au tunnel : interface `vxdhcp`, sous-réseau `192.168.100.0/24`, pool de `.100` à `.200`, et une réservation de `192.168.100.50` pour la MAC `02:00:00:00:00:02`. Les baux sont d'abord stockés dans un fichier (backend `memfile`).

```json
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": [ "vxdhcp" ] },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.100.0/24",
        "pools": [ { "pool": "192.168.100.100 - 192.168.100.200" } ],
        "option-data": [
          { "name": "routers", "data": "192.168.100.1" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "lab.local" }
        ],
        "reservations": [
          {
            "hw-address": "02:00:00:00:00:02",
            "ip-address": "192.168.100.50",
            "hostname": "client-reserve"
          }
        ]
      }
    ]
  }
}
```

![dhcp-11](images/dhcp-11.png)

La réservation est placée hors du pool, pour qu'aucune autre machine ne reçoive cette adresse.

---

## 4. Étape 2 — Validation de la syntaxe et redémarrage

```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

Le test est lancé sous l'utilisateur du service (`_kea`), ce qui vérifie aussi que Kea peut lire le fichier. Il charge le sous-réseau `192.168.100.0/24` et indique l'écoute sur `vxdhcp`.

![dhcp-12](images/dhcp-12.png)

```bash
sudo systemctl restart kea-dhcp4-server
systemctl status kea-dhcp4-server --no-pager
sudo journalctl -u kea-dhcp4-server -n 15 --no-pager
```

![dhcp-13](images/dhcp-13.png)

![dhcp-14](images/dhcp-14.png)

---

## 5. Étape 3 — Observation du cycle DORA

### 5.1 Déclenchement de la demande

Sur VM1, le trafic de l'interface `vxdhcp` est enregistré pendant 90 secondes :

```bash
sudo timeout 90 tcpdump -i vxdhcp -n -w /tmp/dora1.pcap &
```

Sur VM2, une adresse est demandée avec le client `dhclient` :

```bash
sudo dhclient -v -1 vxdhcp
```

Les quatre messages du cycle DORA apparaissent (`DHCPDISCOVER`, `DHCPOFFER`, `DHCPREQUEST`, `DHCPACK`), et VM2 reçoit `192.168.100.50`, l'adresse réservée.

![dhcp-15](images/dhcp-15.png)

![dhcp-16](images/dhcp-16.png)

À l'issue de l'échange, `dhclient` a ajouté une route par défaut via `192.168.100.1` (option « routers » de Kea). Elle est supprimée sur VM2 pour ne pas couper sa connexion Internet :

```bash
sudo ip route del default dev vxdhcp
```

### 5.2 Analyse dans Wireshark

Le fichier a été copié sur le Mac avec `scp` puis ouvert dans Wireshark. Le filtre `bootp` indiqué dans le sujet est obsolète dans Wireshark 5.0.0, qui affiche un avertissement et le remplace par `dhcp` : c'est ce filtre qui a été utilisé. Les quatre paquets Discover, Offer, Request et ACK sont visibles.

![dhcp-17](images/dhcp-17.png)

Le détail du paquet Offer montre le champ `Your (client) IP address` à `192.168.100.50`.

![dhcp-18](images/dhcp-18.png)

---

## 6. Étape 4 — Vérification de la réservation

### 6.1 Trois renouvellements successifs

Le bail est libéré puis redemandé trois fois de suite :

```bash
for i in 1 2 3; do
  sudo dhclient -r vxdhcp
  sudo dhclient -1 vxdhcp
  sudo ip route del default dev vxdhcp 2>/dev/null
  ip -br a show vxdhcp
done
```

À chaque essai, VM2 reçoit `192.168.100.50`.

![dhcp-19](images/dhcp-19.png)

Côté serveur, le fichier de baux `/var/lib/kea/kea-leases4.csv` ne contient que l'adresse `192.168.100.50` associée à la MAC `02:00:00:00:00:02` et au nom `client-reserve`.

![dhcp-20](images/dhcp-20.png)

### 6.2 Contre-épreuve avec une autre MAC

Pour confirmer que c'est bien la réservation qui fixe l'adresse, la MAC de VM2 a été remplacée temporairement par `02:00:00:00:00:03`, inconnue de Kea. Elle reçoit alors `192.168.100.100`, la première adresse du pool. La MAC d'origine a ensuite été rétablie et l'adresse `192.168.100.50` est revenue.

![dhcp-21](images/dhcp-21.png)

---

## 7. Étape 5 — Backend MySQL et API REST

### 7.1 Création de la base et du schéma

```bash
sudo apt install -y mysql-server kea-admin
sudo mysql
```

```sql
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'Passer123';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
EXIT;
```

![dhcp-22](images/dhcp-22.png)

La ligne `SET GLOBAL log_bin_trust_function_creators = 1;` est nécessaire, sinon la création des tables de Kea échoue. Le mot de passe `Passer123` est un mot de passe de laboratoire, repris du cours.

```bash
sudo kea-admin db-init mysql -u kea -p 'Passer123' -n kea
sudo kea-admin db-version mysql -u kea -p 'Passer123' -n kea
```

Le schéma est initialisé en version 22.2, la même que celle indiquée par `kea-dhcp4 -V`.

![dhcp-23](images/dhcp-23.png)

### 7.2 Bascule du backend

Le bloc `lease-database` de type `memfile` est remplacé par un bloc de type `mysql` :

```json
"lease-database": {
  "type": "mysql",
  "name": "kea",
  "user": "kea",
  "password": "Passer123",
  "host": "127.0.0.1",
  "port": 3306
}
```

Le fichier contenant un mot de passe, ses droits sont restreints (`chown root:_kea`, `chmod 640`).

![dhcp-24](images/dhcp-24.png)

Le test de syntaxe passe, le service redémarre et le journal indique l'ouverture de la base MySQL (`opening MySQL lease database`).

![dhcp-25](images/dhcp-25.png)

![dhcp-26](images/dhcp-26.png)

Après un nouveau DORA, le bail apparaît dans la table `lease4` de MySQL :

```bash
sudo mysql kea -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, hostname, expire FROM lease4;"
```

![dhcp-27](images/dhcp-27.png)

![dhcp-28](images/dhcp-28.png)

La ligne obtenue (`192.168.100.50`, `020000000002`, `client-reserve`) confirme que Kea écrit désormais dans MySQL et non plus dans le fichier CSV.

### 7.3 Installation de l'agent de contrôle

```bash
sudo DEBIAN_FRONTEND=noninteractive apt install -y kea-ctrl-agent
ls /usr/lib/aarch64-linux-gnu/kea/hooks/ | grep -i lease
sudo grep -n -E 'http-|authentication|"user"|password|socket-' /etc/kea/kea-ctrl-agent.conf
```

Les vérifications montrent que :

- le module `libdhcp_lease_cmds.so`, nécessaire à la commande `lease4-get-all`, est présent ;
- l'agent écoute sur `127.0.0.1:8000` ;
- l'agent exige une authentification (utilisateur `kea-api`, mot de passe dans `/etc/kea/kea-api-password`).

![dhcp-29](images/dhcp-29.png)

### 7.4 Configuration de Kea pour l'API

Deux blocs sont ajoutés dans la section `Dhcp4` de `kea-dhcp4.conf` : le chargement du hook `lease_cmds` et la socket de contrôle utilisée par l'agent.

```json
"control-socket": {
  "socket-type": "unix",
  "socket-name": "/run/kea/kea4-ctrl-socket"
},
"hooks-libraries": [
  { "library": "/usr/lib/aarch64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" }
]
```

![dhcp-30](images/dhcp-30.png)

Le test de syntaxe passe, puis `kea-dhcp4-server` et `kea-ctrl-agent` sont redémarrés et sont tous deux actifs.

![dhcp-31](images/dhcp-31.png)

### 7.5 Interrogation des baux par l'API REST

```bash
curl -s -u kea-api:Passer123 -X POST -H "Content-Type: application/json" \
  -d '{ "command": "lease4-get-all", "service": ["dhcp4"] }' \
  http://127.0.0.1:8000 | python3 -m json.tool
```

La réponse contient le bail de VM2 : `192.168.100.50`, MAC `02:00:00:00:00:02`, nom `client-reserve`. Ce bail est lu depuis la base MySQL.

![dhcp-32](images/dhcp-32.png)

---

## 8. Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| Risque de conflit avec le DHCP de macOS | Le réseau partagé d'UTM a déjà un serveur DHCP | Réseau isolé : tunnel VXLAN `vxdhcp` entre les deux VM |
| Ping VM2 → VM1 impossible | Le réseau partagé d'UTM isole les VM entre elles | Passage par Tailscale (adresses `100.x`) pour porter le tunnel |
| `apt` ne résout pas `ports.ubuntu.com` | `resolv.conf` géré par Tailscale (`100.100.100.100`) | `tailscale set --accept-dns=false` et serveur DNS indiqué à la main |
| `apt install` figé sans rien afficher | Une question de configuration cachée par `\| tail`, bloquée à `dpkg-preconfigure` | Processus arrêté, relance avec `DEBIAN_FRONTEND=noninteractive` |
| Perte de la route par défaut de VM2 | `dhclient` applique l'option « routers » de Kea | Suppression de la route avec `ip route del default dev vxdhcp` |
| Filtre `bootp` sans résultat | Nom obsolète dans Wireshark 5.0.0 | Utilisation du filtre `dhcp` |
| Chemins du cours inadaptés | Interface `enp0s3` et architecture x86 dans le cours | Interface `vxdhcp`, chemin `aarch64-linux-gnu` |
| `lease4-get-all` non utilisable avec la configuration du cours | Le cours ne charge pas le hook `lease_cmds` et ne déclare pas de `control-socket` | Ajout des deux blocs dans `kea-dhcp4.conf` |
| Erreur 401 attendue avec la commande `curl` du cours | L'agent exige une authentification (`kea-api`) | Option `-u kea-api:<mot de passe>` |
| Échec possible de `kea-admin db-init` | Journal binaire MySQL actif | `SET GLOBAL log_bin_trust_function_creators = 1;` |

---

## 9. Conclusion

Le serveur Kea a été déployé et configuré avec un sous-réseau, un pool d'adresses et une réservation par adresse MAC. Le cycle DORA a été observé dans Wireshark. Le client réservé reçoit à chaque renouvellement l'adresse `192.168.100.50`, tandis qu'un client inconnu reçoit une adresse du pool.

Le backend a ensuite été basculé vers MySQL, et la commande `lease4-get-all` de l'API REST de `kea-ctrl-agent` renvoie le bail depuis la base, ce qui répond au point de vérification du sujet.

Deux éléments absents du cours se sont révélés nécessaires pour l'étape finale : le hook `lease_cmds` avec la socket de contrôle, et l'authentification de l'agent. Le travail sur le réseau (tunnel VXLAN) a été le point le plus délicat de ce TP, en raison de l'isolation des VM sous UTM.
