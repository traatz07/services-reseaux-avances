# Services Réseaux Avancés — Travaux pratiques

Dépôt regroupant les rapports de travaux pratiques du module **Services Réseaux Avancés**.

| | |
|---|---|
| **Auteure** | Khadijatou Oumy Traore |
| **Classe** | L3 GLSI-A |
| **Établissement** | École Supérieure Polytechnique de Dakar (ESP/UCAD) |
| **Module** | Services Réseaux Avancés |
| **Enseignant** | Dr Gueye |

---

## Rapports de TP

| TP | Sujet | Rapport |
|---|---|---|
| VNC / noVNC | Accès graphique à distance avec VNC, puis dans un navigateur avec noVNC | [tp-vnc-novnc.md](tp-vnc-novnc.md) |
| RDP | Accès à distance par le protocole RDP | [tp-rdp.md](tp-rdp.md) |
| DHCP avec Kea | Serveur DHCP Kea : sous-réseau, pool, réservation par adresse MAC, cycle DORA observé dans Wireshark, backend MySQL et API REST | [tp-dhcp-kea.md](tp-dhcp-kea.md) |

---

## Organisation du dépôt

```
.
├── README.md
├── tp-vnc-novnc.md
├── tp-rdp.md
├── tp-dhcp-kea.md
└── images/        captures d'écran des rapports
```

Chaque rapport est un fichier Markdown. Les captures d'écran sont rangées dans le dossier `images/` et numérotées par TP (par exemple `dhcp-01.png` à `dhcp-32.png` pour le TP DHCP), dans l'ordre où elles apparaissent dans le rapport.

---

## Environnement de travail

- **Machine hôte :** MacBook Pro M1 (macOS)
- **Virtualisation :** UTM, avec deux machines virtuelles Ubuntu (arm64)
- **Outils selon les TP :** Wireshark, `tcpdump`, Tailscale, MySQL, Kea
