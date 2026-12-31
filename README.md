<p>
  ☕ <strong>Si cette carte vous est utile, vous pouvez soutenir le projet :</strong>
</p>

<div style="white-space: nowrap; line-height: 0;">
  <a
    href="https://www.buymeacoffee.com/Marlboro62"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://img.buymeacoffee.com/button-api/?text=Offrir%20un%20caf%C3%A9&emoji=%E2%98%95&slug=Marlboro62&button_colour=FF5F5F&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00"
    alt="Offrir un café sur Buy Me a Coffee"
    height="45"
    style="display: block; border: 0;"
  ></a>&nbsp;&nbsp;<a
    href="https://ko-fi.com/M4M2QL45X"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://storage.ko-fi.com/cdn/kofi6.png?v=6"
    alt="Soutenir le projet sur Ko-fi"
    height="45"
    style="display: block; border: 0;"
  ></a>
</div>

# Cartes Serveur HA

[![Release](https://img.shields.io/github/v/release/Marlboro62/serveur-ha-card)](https://github.com/Marlboro62/serveur-ha-card/releases)
[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://hacs.xyz/)
[![Marketplace Default](https://img.shields.io/badge/Marketplace-Default-41BDF5.svg)](https://www.home-assistant.io/integrations/marketplace/)
[![Licence](https://img.shields.io/github/license/Marlboro62/serveur-ha-card)](LICENSE)
[![Home Assistant 2024.1+](https://img.shields.io/badge/Home%20Assistant-2024.1%2B-41BDF5.svg)](https://www.home-assistant.io/)

[![CI](https://img.shields.io/github/actions/workflow/status/Marlboro62/serveur-ha-card/release.yml?branch=main&label=CI)](https://github.com/Marlboro62/serveur-ha-card/actions/workflows/release.yml)
[![Activité des commits](https://img.shields.io/github/commit-activity/y/Marlboro62/serveur-ha-card)](https://github.com/Marlboro62/serveur-ha-card/commits/main)
[![Forum HACF](https://img.shields.io/badge/forum-HACF-green.svg)](https://forum.hacf.fr/t/84944)

> **🌍 Traductions :** [Documentation anglaise](README.en.md) · [Dokumentacja polska](README.pl.md). Les 16 cartes prennent en charge `language: auto` (langue de Home Assistant), `language: fr` (français), `language: en` (anglais), `language: pl` (polonais), `language: de` (allemand), `language: es` (espagnol), `language: it` (italien) et `language: nl` (néerlandais). Toute autre langue de Home Assistant affiche l'anglais. Le choix de la langue est également disponible dans chaque éditeur visuel.


**Treize cartes Lovelace indépendantes, dans un seul fichier**, pour surveiller l'infrastructure de Home Assistant. Elles ont le style des cartes MyElectricalData new ([Carte Enedis Linky New](https://github.com/Marlboro62/content-card-linky-new)) : thème bleu nuit, version claire, ou thème Home Assistant.

| Type | Carte |
| --- | --- |
| `custom:serveur-ha-card` | **Serveur** (Raspberry Pi, mini-PC, VM) : CPU, température, RAM, disque, réseau, uptime, ventilateur, alimentation sur 24 h, sauvegardes et Google Drive |
| `custom:serveur-ha-maj-card` | **Home Assistant** : version, mises à jour Core / Supervisor / OS, base de données, certificat SSL et applications |
| `custom:serveur-ha-nas-card` | **NAS Synology** : santé des volumes et disques, CPU, RAM, températures, ventilateur, actions, réseau et onduleur |
| `custom:serveur-ha-dns-card` | **Filtrage DNS** (AdGuard Home ou Pi-hole) : requêtes, part bloquée, temps de réponse, protection et réglages, pause, mises à jour |
| `custom:serveur-ha-linux-card` | **Serveurs Linux** ([Linux Update Dashboard](https://github.com/TheDuffman85/linux-update-dashboard)) : mises à jour en attente, sécurité, paquets, redémarrage requis, installation confirmée en deux clics |
| `custom:serveur-ha-proxmox-card` | **Proxmox VE** : nœuds, stockages, VM et conteneurs (état, CPU, RAM, uptime), mises à jour, démarrage et arrêt confirmés en deux clics |
| `custom:serveur-ha-asus-card` | **Routeur ASUS ou OpenWrt** ([AsusRouter](https://github.com/Vaskivskyi/ha-asusrouter)) : Internet et IP publique, débits, Wi-Fi et réseaux invités, ports Ethernet, appareils connectés, VPN, firmware, températures, redémarrage confirmé en deux clics |
| `custom:serveur-ha-freebox-card` | **Freebox** (intégration Freebox) : Internet et IP publique, débits, test de débit (Speedtest), températures, disques et RAID, Wi-Fi, appels manqués, appareils connectés, redémarrage confirmé |
| `custom:serveur-ha-livebox-card` | **Livebox** ([intégration Livebox](https://github.com/cyr-ius/hass-livebox-component)) : Internet et IP publique, débits, test de débit (Speedtest), ligne fibre ou xDSL, Wi-Fi et Wi-Fi invité, appels manqués, appareils connectés, redémarrage confirmé |
| `custom:serveur-ha-ping-card` | **Réseau** (intégration Ping) : appareils en ligne ou hors ligne, latence, gigue et perte de paquets, groupés par type ou par pièce, groupes dépliables |
| `custom:serveur-ha-zigbee-card` | **Zigbee et piles** : piles à changer et piles faibles, appareils Zigbee hors ligne, signal faible ou silencieux, état du pont Zigbee2MQTT |
| `custom:serveur-ha-wireguard-card` | **VPN WireGuard** ([WGDashboard](https://github.com/donaldzou/WGDashboard)) : serveurs, pairs connectés, dernier handshake, données reçues et envoyées |
| `custom:serveur-ha-glances-card` | **Serveurs Glances** : CPU, RAM, disques par point de montage, températures, ventilateurs, réseau et processus de chaque serveur, repliés en une ligne |
| `custom:serveur-ha-media-card` | **Serveurs multimédia** (Plex, Jellyfin, Emby) : ce qui est en lecture, qui regarde et sur quel lecteur, avancement, bibliothèques, mise à jour du serveur |
| `custom:serveur-ha-omv-card` | **OpenMediaVault** : système (uptime, version, charge, CPU, RAM), systèmes de fichiers, disques (température, SMART), services, réseau, mises à jour, redémarrage et arrêt confirmés en deux clics |
| `custom:serveur-ha-github-card` | **GitHub** *(bêta)* : issues et pull requests ouvertes sur les dépôts d'un compte, groupées par dépôt, avec les **nouvelles** depuis la dernière visite, sans jeton ni intégration |

**Pare-feu OPNsense** : la carte a son propre dépôt, [Carte OPNsense](https://github.com/Marlboro62/opnsense-card) (`custom:opnsense-card`).

*Basées sur les idées et propositions de [@WarC0zes](https://forum.hacf.fr/u/warc0zes/summary) sur le forum HACF : merci à lui !*

**Aucune dépendance** : pas de button-card, pas de browser_mod, pas d'image ni de page HTML à déposer dans `/local`. Les capteurs sont **détectés automatiquement**, en français comme en anglais, et chaque élément sans capteur est simplement masqué.

| Serveur | Home Assistant | NAS Synology |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/serveur-sombre.png" alt="Serveur" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/home-assistant.png" alt="Home Assistant" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/nas.png" alt="NAS" width="300"> |

| Serveur en alerte | Clair | NAS en alerte |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/serveur-alerte.png" alt="Serveur en alerte" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/serveur-clair.png" alt="Serveur clair" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/nas-alerte.png" alt="NAS en alerte" width="300"> |

| Proxmox VE | Proxmox chargé, mise à jour | Proxmox clair |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/proxmox.png" alt="Proxmox" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/proxmox-alerte.png" alt="Proxmox chargé" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/proxmox-clair.png" alt="Proxmox clair" width="300"> |

| Filtrage DNS | Protection coupée | Filtrage DNS clair |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/dns.png" alt="Filtrage DNS" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/dns-coupe.png" alt="Protection coupée" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/dns-clair.png" alt="Filtrage DNS clair" width="300"> |

| Serveurs Linux | Sécurité, redémarrage, paquets | Serveurs Linux clair |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/linux.png" alt="Serveurs Linux" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/linux-alerte.png" alt="Serveurs Linux en alerte" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/linux-clair.png" alt="Serveurs Linux clair" width="300"> |

| OpenMediaVault | Disque en alerte | OpenMediaVault clair |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/omv.png" alt="OpenMediaVault" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/omv-alerte.png" alt="OpenMediaVault, disque en alerte" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/omv-clair.png" alt="OpenMediaVault clair" width="300"> |

| Routeur ASUS | Chargé, mise à jour du firmware | Routeur ASUS clair |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/asus.png" alt="Routeur ASUS" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/asus-alerte.png" alt="Routeur ASUS chargé" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/asus-clair.png" alt="Routeur ASUS clair" width="300"> |

| Réseau, appareils hors ligne | Réseau | Réseau clair, lent, pertes |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/ping-alerte.png" alt="Réseau, appareils hors ligne" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/ping.png" alt="Réseau" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/ping-clair.png" alt="Réseau clair" width="300"> |

| VPN WireGuard | Serveurs repliés | WireGuard clair, aucun pair |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/wireguard.png" alt="VPN WireGuard" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/wireguard-replie.png" alt="VPN WireGuard replié" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/wireguard-clair.png" alt="VPN WireGuard clair" width="300"> |

| Serveurs Glances | Serveur chaud, disque plein | Glances clair |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/glances.png" alt="Serveurs Glances" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/glances-alerte.png" alt="Serveurs Glances en alerte" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/glances-clair.png" alt="Serveurs Glances clair" width="300"> |

| Serveurs multimédia | Rien en lecture, lecteurs dépliés | Multimédia clair |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/multimedia.png" alt="Serveurs multimédia" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/multimedia-repos.png" alt="Serveurs multimédia au repos" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/multimedia-clair.png" alt="Serveurs multimédia clair" width="300"> |

| Zigbee et piles | Hors ligne, pont coupé | Zigbee et piles clair |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/zigbee.png" alt="Zigbee et piles" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/zigbee-panne.png" alt="Zigbee, appareils hors ligne et pont coupé" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/zigbee-clair.png" alt="Zigbee et piles, clair" width="300"> |

| Freebox | Livebox | Routeur OpenWrt |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/freebox.png" alt="Freebox" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/livebox.png" alt="Livebox" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/openwrt.png" alt="Routeur OpenWrt" width="300"> |

| GitHub |
| --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/images/github.png" alt="GitHub" width="300"> |

*Aperçus réalisés avec la démo et des valeurs fictives (noms, adresses IP, nœuds et invités inventés).*

**[▶ Essayer la démo en ligne](https://marlboro62.github.io/serveur-ha-card/docs/demo.html)** : les 16 cartes avec des données simulées (Raspberry Pi ou VM, mises à jour, certificat SSL, NAS sain ou en panne, coupure de courant, Proxmox normal, chargé ou avec un nœud hors ligne, filtrage DNS normal ou coupé, serveurs Linux à jour ou en retard), en sombre ou clair, sur téléphone ou PC, avec le YAML à copier.


### Sécurité des traductions et performances

Seuls les **libellés fournis par les cartes** sont traduits. Les noms d'appareils et d'entités Home Assistant, les titres YAML personnalisés, les contenus Plex et les données GitHub restent inchangés. Les fragments statiques des modèles HTML sont mis en cache par langue et par carte, sans parcourir le Shadow DOM à chaque rendu. Un catalogue commun de messages assure une traduction cohérente des états et alertes entre toutes les cartes, avec des clés distinctes lorsque le sens diffère (volume de stockage et volume audio, par exemple). Les erreurs asynchrones de GitHub et du lecteur multimédia sont localisées lors de l'affichage, sans toucher aux données des utilisateurs. `Intl.RelativeTimeFormat` est utilisé pour les dates relatives dans les autres langues, tandis que le format français d'origine reste inchangé. `CARD_VERSION` reste `0.17.0` ; la version de publication est définie par le mainteneur.

Tests de régression : `node tests/i18n-smoke.test.cjs` et `node tests/i18n-review-regression.test.cjs` (tests simulés ; une validation sous Home Assistant reste recommandée).


## Installation

### Avec HACS (recommandé)

1. Dans HACS, cherchez **Cartes Serveur HA** et installez-les.
2. Rechargez la page (Ctrl+F5).

Si la carte n'apparaît pas encore dans la recherche de HACS, ajoutez le dépôt à la main : menu **⋮** → **Dépôts personnalisés**, adresse `https://github.com/Marlboro62/serveur-ha-card`, type **Tableau de bord** (Dashboard), puis cherchez **Cartes Serveur HA**.

### Manuellement

1. Téléchargez [`serveur-ha-card.js`](https://raw.githubusercontent.com/Marlboro62/serveur-ha-card/main/serveur-ha-card.js) (clic droit → Enregistrer sous) et copiez-le dans `/config/www/`.
2. **Paramètres → Tableaux de bord → ⋮ → Ressources → Ajouter une ressource** : URL `/local/serveur-ha-card.js`, type **Module JavaScript**.
3. Rechargez la page (Ctrl+F5).

Toutes les cartes ont un **éditeur visuel** et acceptent `theme` : `v2` (bleu nuit MyElectricalData), `auto` (clair ou sombre selon Home Assistant) ou `ha` (thème Home Assistant).

---

## Options communes

| Option | Rôle | Par défaut |
| --- | --- | --- |
| `text_size` | Taille du texte, en % (70 à 200) : toute la carte s'agrandit, texte et icônes, sans rien couper. Aussi dans l'éditeur visuel | `100` |

```yaml
type: custom:serveur-ha-dns-card
text_size: 120
```

### Lien d'administration *(bêta)*

Une icône ouvre l'interface d'administration de l'équipement dans un nouvel onglet : à côté du titre, et à côté de chaque équipement sur les cartes qui en ont plusieurs (invités Proxmox, appareils Ping, serveurs Glances, WireGuard, multimédia et Linux). Toutes les cartes l'ont, sauf Home Assistant (mises à jour), Zigbee et GitHub.

L'adresse est celle donnée par l'intégration (« Visiter » sur la page de l'appareil dans Home Assistant). Sans adresse, il n'y a pas d'icône : la carte ne devine jamais l'adresse à partir de l'IP.

| Option | Rôle | Par défaut |
| --- | --- | --- |
| `admin_url` | Adresse à ouvrir (`http://…` ou `https://…`) ; ou, si la carte a plusieurs équipements, une liste `nom: adresse` (nom affiché sur la carte, ou IP pour la carte Réseau) | adresse de l'intégration |
| `show_admin` | Afficher le lien | `true` |

```yaml
type: custom:serveur-ha-livebox-card
admin_url: http://192.168.1.1
```

```yaml
type: custom:serveur-ha-glances-card
admin_url:
  Serveur 1: https://192.168.1.40:9090
  Raspberry Pi: http://192.168.1.60
```

Une adresse locale ne s'ouvre que depuis votre réseau (ou par un VPN).

## Carte Serveur — `custom:serveur-ha-card`

```yaml
type: custom:serveur-ha-card
title: Raspberry Pi 4 4Go
icon: mdi:raspberry-pi
icon_color: "#E30B5D"
ram_total: 3800
```

### Ce qu'elle affiche

- **En-tête** : nom, IP et température CPU, avec les voyants **Alimentation**, **Ventilateur** et **Backup**.
- **Informations** : adresses IP interne et externe, uptime (dernier reboot et dernier redémarrage de HA), ventilateur. Sous l'uptime, le **nombre de redémarrages de HA** sur 24 h et sur 7 jours (heures au survol), en orange à partir de `restart_warn` redémarrages en 24 h.
- **Réparations** : les réparations en cours de **Paramètres › Système › Réparations** (6 au plus, les ignorées en moins), avec leur gravité et l'intégration concernée. Un clic ouvre la page des réparations. La section n'apparaît que s'il y en a.
- **Ressources** : CPU, température, RAM, RAM libre et disque, avec des jauges colorées selon des seuils.
- **Débits réseau** : download et upload.
- **Alimentation** : historique des **24 dernières heures** en 24 segments d'une heure (vert = OK, rouge = sous-tension, gris = inconnu), avec la durée de chaque état au survol.
- **Sauvegardes / Google Drive Backup** : taille des sauvegardes, état de la dernière sauvegarde automatique, espace utilisé, dates de la dernière et de la prochaine.

### Capteurs détectés

| Élément | Intégration | Exemple d'entité |
| --- | --- | --- |
| CPU, température, RAM, RAM libre, disque, débits, dernier démarrage | **System Monitor** | `sensor.system_monitor_utilisation_du_processeur` |
| Disque (repli sans System Monitor) | Supervisor | `sensor.home_assistant_host_disk_used` |
| IP interne | **Local IP** ou System Monitor | `sensor.local_ip` |
| IP externe | **DNS IP**, ou attribut `wan_ipaddress` / `external_ip` d'un routeur | `binary_sensor.wan_status` |
| Redémarrage de HA | **Uptime** (nom libre) | `sensor.temps_online` |
| Alimentation | **Raspberry Pi Power Supply Checker** | `binary_sensor.rpi_power_status` |
| Ventilateur | une entité `fan.*` (ex. `fan.rpi_cooling_fan`), ou un capteur en rpm ou % via `fan:` | `fan.rpi_cooling_fan` |
| Sauvegardes | **Sauvegarde** (backup) | `event.backup_sauvegarde_automatique` |
| Google Drive | **Google Drive** | `sensor.xxx_used_storage` |

Les capteurs de System Monitor sont souvent **désactivés par défaut** : activez-les dans **Paramètres → Appareils et services → System Monitor**.

### Options

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title`, `subtitle` | Titre et sous-titre | `Serveur`, `Serveur Home Assistant` |
| `icon`, `icon_color` | Icône de l'en-tête et sa couleur | logo de la carte |
| `fan` | Ventilateur : `fan.*` ou capteur en rpm / % | détecté (`fan.*rpi*`, `*cooling*`…) |
| `ram_total` | RAM totale en MiB : la barre « RAM libre » devient libre / total | — |
| `net_max` | Pleine échelle des barres réseau (Mbit/s) | `100` |
| `cpu_warn` / `cpu_alert`, `ram_warn` / `ram_alert`, `disk_warn` / `disk_alert` | Seuils orange / rouge en % | `70/90`, `75/90`, `75/90` |
| `temp_warn` / `temp_alert` | Seuils de température | `60` / `75` °C |
| `backup_title` | Titre de la section sauvegardes | `Google Drive Backup` si Google Drive, sinon `Sauvegardes` |
| `navigation_path` | Page ouverte en cliquant sur le titre | fiche de l'IP |
| `ip_ext_attribute` | Attribut portant l'IP externe | détecté |
| `show_info`, `show_resources`, `show_network`, `show_power`, `show_backup` | Afficher chaque section | `true` |
| `show_fan` | Afficher le ventilateur (voyant, tuile et mode). `false` le masque même s'il est détecté | `true` |
| `show_restarts` | Nombre de redémarrages de HA sous l'uptime (capteur **Uptime** requis) | `true` |
| `restart_warn` | Redémarrages en 24 h à partir desquels la ligne passe en orange | `3` |
| `show_repairs` | Section des réparations en cours | `true` |
| `entities` | Capteurs choisis à la main (voir ci-dessous) | — |

Clés de `entities:` : `cpu`, `temperature`, `ram`, `ram_free`, `disk`, `disk_used`, `disk_total`, `net_in`, `net_out`, `ip`, `ip_ext`, `last_boot`, `ha_start`, `power`, `fan`, `backup_state`, `backup_event`, `backup_last`, `backup_next`, `drive_size`, `drive_used`, `drive_total`, `drive_count`.

Un **appui long** sur la tuile du ventilateur (entité `fan.*`) l'allume ou l'éteint.

---

## Carte Home Assistant — `custom:serveur-ha-maj-card`

```yaml
type: custom:serveur-ha-maj-card
```

- **En-tête** : version du Core, voyants **Core**, **Supervisor** et **OS** (vert = à jour, orange = mise à jour disponible).
- **Mises à jour système** : version installée et nouvelle version disponible.
- **Informations** : taille de la base de données (`sensor.*_db_size`) et expiration du **certificat SSL** (intégration *Certificate Expiry*), vert au-delà de 30 jours, orange en dessous, rouge sous 20 jours.
- **Applications** : les mises à jour des **add-ons**, trouvées automatiquement avec leur icône, celles à mettre à jour en premier.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title`, `subtitle` | Titre et sous-titre | `Home Assistant`, `Serveur domotique` |
| `database`, `ssl` | Capteurs de la base et du certificat | détectés |
| `ssl_warn` / `ssl_alert` | Seuils du certificat, en jours | `30` / `20` |
| `include_hacs` | Ajouter les mises à jour HACS | `false` |
| `include_devices` | Ajouter les firmwares d'appareils (Zigbee, ESPHome…) | `false` |
| `apps` | Liste choisie à la main (`entity`, `name`, `icon`, `picture`) | add-ons détectés |
| `exclude` | Entités `update.*` à masquer | — |
| `updates_first` | Mises à jour en attente en premier | `true` |
| `show_system`, `show_info`, `show_apps` | Afficher chaque section | `true` |

---

## Carte NAS Synology — `custom:serveur-ha-nas-card`

```yaml
type: custom:serveur-ha-nas-card
title: Synology DS214+
volume_name: HDD 4 To
ups_name: Green Cell 600VA
actions:
  - switch.ds214
  - entity: switch.minipc
    name: Mini PC N95
```

- **En-tête** : NAS disponible ou non, IP, état du volume, voyants **NAS**, **HDD**, **Sécurité** et **UPS**.
- **Informations** : adresses IP, santé (volume, sécurité), uptime et **DSM** (version installée, À jour ou version disponible). Un clic sur **Santé** ouvre l'**état de chaque disque** (état, SMART, secteurs défectueux, durée de vie, température).
- **Ressources** : CPU, RAM, chaque volume et les **disques USB** branchés sur le NAS.
- **Températures et ventilation** : NAS et chaque disque (orange à 45 °C, rouge à 55 °C), mode du ventilateur (**appui long** : mode suivant).
- **Actions** : **Éteindre / Allumer** le NAS (arrêt propre par DSM quand il est allumé, Wake on LAN ou prise quand il est éteint), **Redémarrer** (confirmation en deux clics pour les deux) et vos interrupteurs (**appui long** : marche / arrêt).
- **Débits réseau** et **onduleur** NUT : état, tension d'entrée et de sortie, charge, batterie.
- **Sauvegardes HA** : les sauvegardes de Home Assistant envoyées sur ce NAS, par l'agent de sauvegarde de Synology DSM ou par un partage réseau du Supervisor dont le serveur est le NAS. La carte affiche la dernière sauvegarde complète (âge et taille), le nombre de sauvegardes et l'espace occupé, et la prochaine sauvegarde automatique, ou la date du dernier échec d'envoi. Le voyant **Backup** passe au rouge après un échec, ou sans sauvegarde complète depuis `backup_warn_days` jours. Un clic ouvre la page des sauvegardes. Quand le NAS est éteint ou injoignable, ses sauvegardes ne peuvent pas être lues : la section l'indique, et si le NAS fait encore partie de la sauvegarde automatique, elle prévient que l'envoi échouera (voyant **Backup** rouge). Il faut un compte administrateur.

Les entités sont trouvées via l'intégration **Synology DSM**, pour **tous les volumes et tous les disques**. Les états (Normal, Dégradé, En panne…) sont traduits en français.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `device` | Appareil Synology DSM | le premier trouvé |
| `prefix` | Préfixe des entités, si le registre ne suffit pas | `diskstation` |
| `title`, `icon`, `icon_color` | En-tête | nom de l'appareil, `mdi:nas` |
| `tracker` | `device_tracker` du NAS (adresse IP ; NAS éteint s’il est absent et que les capteurs DSM sont indisponibles) | détecté (traceur de l’appareil, sinon celui qui porte l’adresse ou la MAC du NAS, sinon son nom) |
| `ip` | Adresse IP du NAS (ex. `192.168.1.20`) ou entité qui la porte | traceur, sinon adresse de l'intégration Synology DSM |
| `dsm_update` | Entité de mise à jour DSM (`null` pour masquer la tuile) | détectée |
| `volume_name` | Nom du volume 1 | `Volume 1` |
| `fan` | Mode du ventilateur (`select`) | détecté |
| `reboot` | Bouton de redémarrage (`null` pour le masquer) | détecté |
| `shutdown` | Bouton d'arrêt du NAS, affiché quand le NAS est allumé (`null` pour le masquer) | bouton « Arrêter » de Synology DSM |
| `power_on` | Allumage du NAS, affiché quand il est éteint : bouton **Wake on LAN**, prise (`switch`) ou script | bouton Wake on LAN dont le nom contient celui du NAS |
| `usb` | Disques USB dans Ressources : capteurs d'espace utilisé en % (`entity`, `name`, `icon`) | capteurs DSM en % dont le nom contient « usb » |
| `actions` | Interrupteurs et boutons (`entity`, `name`, `icon`) | — |
| `ups_device`, `ups_name`, `ups` | Onduleur NUT (appareil, nom, capteurs) | le premier trouvé |
| `net_max` | Pleine échelle des barres réseau (Mbit/s) | `1000` |
| `temp_warn` / `temp_alert` | Seuils de température | `45` / `55` °C |
| `navigation_path` | Page ouverte en cliquant sur le titre | — |
| `show_info`, `show_resources`, `show_thermal`, `show_actions`, `show_network`, `show_ups` | Afficher chaque section | `true` |
| `collapse_ups` | Section Onduleur repliée au premier affichage ; le bouton ⌄ de l'en-tête la replie ou la déplie, et la carte s'en souvient | `false` |
| `show_fan` | Afficher le ventilateur (tuile et mode). `false` le masque même s'il est détecté | `true` |
| `show_backups` | Section **Sauvegardes HA** et voyant **Backup** | `true` |
| `backup_warn_days` | Jours sans sauvegarde complète sur ce NAS avant l'alerte (orange, voyant rouge) | `8` |
| `backup_agent` | Agent de sauvegarde à suivre, ou liste d'agents (ex. `hassio.Backups`, `synology_dsm.<numéro de série>`) | détecté |

D'autres exemples sont dans [`exemples/`](https://github.com/Marlboro62/serveur-ha-card/blob/main/exemples/).

## Carte Proxmox VE — `custom:serveur-ha-proxmox-card`

```yaml
type: custom:serveur-ha-proxmox-card
```

Tout est détecté à partir de l'intégration **Proxmox VE** ([dougiteixeira/proxmoxve](https://github.com/dougiteixeira/proxmoxve), version 5 ou 6 et plus), en français comme en anglais.

- **En-tête** : nombre de nœuds et d'invités en marche, voyants **Nœuds** (rouge si un nœud est hors ligne) et **Mise à jour**.
- **Un onglet par nœud**, avec le nombre d'invités en marche et une flèche orange quand une mise à jour Proxmox est disponible.
- **Nœud** : en ligne ou hors ligne, uptime, version de Proxmox et mise à jour, jauges **CPU** et **RAM** (Go utilisés sur le total).
- **Stockage** : chaque stockage du nœud (local, local-lvm, sauvegardes…), orange à 80 %, rouge à 90 %.
- **Invités** : une ligne par VM ou conteneur LXC, avec son état, son uptime, le CPU et la RAM ; ceux en marche d'abord, ceux arrêtés en grisé. Un clic ouvre la fiche Home Assistant.
- **Boutons** : **Démarrer** un invité arrêté, **Redémarrer** ou **Arrêter** un invité en marche, **Tout démarrer**, **Redémarrer** ou **Arrêter** le nœud. Chaque bouton demande **un second clic dans les 5 secondes** pour confirmer : le premier clic l'arme (coche orange), le second envoie l'ordre. Aucun bouton quand le nœud est hors ligne.
- **Stockage par nœud** : l'intégration crée un seul appareil par nom de stockage pour tous les nœuds ; la carte retrouve le nœud de chaque série de capteurs dans leur identifiant unique (registre des entités).

> Pour un conteneur, « Arrêter » de l'intégration Proxmox VE est un **arrêt immédiat** (Stop), pas un arrêt propre du système. Pour un invité qui écrit sur disque (base de données, NAS), préférez l'arrêt depuis Proxmox.
- **Onduleur** : si un onduleur est suivi par l'intégration **Network UPS Tools (NUT)**, la carte affiche son état (secteur ou batterie), les tensions d'entrée et de sortie, la charge et la batterie, avec un voyant **UPS** dans l'en-tête (rouge sur batterie). Pratique quand le serveur Proxmox est protégé par l'onduleur, sans NAS.
- **Protection** : la VM qui fait tourner Home Assistant (nom contenant « haos » ou « home assistant ») n'a **ni arrêt ni redémarrage**, et son nœud non plus, pour ne pas couper Home Assistant d'un clic. L'option `protect` choisit d'autres invités.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title`, `icon`, `icon_color` | En-tête | `Proxmox`, `mdi:server-network` |
| `nodes` | Nœuds affichés (liste de noms) | tous |
| `protect` | Invités sans arrêt ni redémarrage (liste de noms) | la VM Home Assistant |
| `sort` | Ordre des invités : `status` (en marche d'abord), `name`, `cpu`, `ram` | `status` |
| `hide_stopped` | Masquer les invités arrêtés | `false` |
| `ups_device`, `ups_name`, `ups` | Onduleur NUT (appareil, nom, capteurs) | le premier trouvé |
| `show_node`, `show_storage`, `show_guests`, `show_actions`, `show_ups` | Afficher chaque section, et les boutons | `true` |
| `collapse_guests` | Section Invités repliée au premier affichage ; le bouton ⌄ de l'en-tête la replie ou la déplie, et la carte s'en souvient | `false` |
| `collapse_ups` | Section Onduleur repliée au premier affichage ; le bouton ⌄ de l'en-tête la replie ou la déplie, et la carte s'en souvient | `false` |
| `theme` | `v2`, `auto` ou `ha` | `v2` |

```yaml
type: custom:serveur-ha-proxmox-card
nodes: [pve1, pve2]
protect: [home-assistant, routeur]
sort: cpu
```

## Carte OpenMediaVault — `custom:serveur-ha-omv-card`

```yaml
type: custom:serveur-ha-omv-card
```

Une carte Lovelace ne peut pas se connecter elle-même à OpenMediaVault (le navigateur le bloque, et il faudrait mettre le mot de passe dans la carte). Elle lit donc les capteurs de l'intégration **OpenMediaVault** de [SlyBase](https://github.com/SlyBase/homeassistant-openmediavault), pour **OMV 7 et 8** :

1. HACS › chercher **OpenMediaVault (OMV)** › Télécharger, puis redémarrer Home Assistant ;
2. **Paramètres › Appareils et services › Ajouter une intégration › OpenMediaVault** : adresse (sans `http://` ni port), compte administrateur OMV, port `80` (ou `443` avec SSL).

Tout est ensuite détecté :

- **En-tête** : en ligne ou hors ligne, version d'OMV, adresse IP et nom d'hôte, voyants **OMV**, **Disques** (rouge si SMART mauvais, secteurs défectueux ou erreurs CRC), **Mise à jour** et **Redémarrage requis** (orange), **UPS**.
- **Système** : uptime, version d'OMV et paquets à installer, charge moyenne (1, 5 et 15 min), jauges **CPU**, **RAM** (Mo ou Go utilisés sur le total) et température du processeur quand elle existe.
- **Systèmes de fichiers** : chaque partition (ex. `sdb1`), avec l'espace utilisé sur le total ; orange à 80 %, rouge à 90 %.
- **Disques** : chaque disque avec son modèle, sa température (orange à 45 °C, rouge à 55 °C), son état **SMART**, les secteurs défectueux et les erreurs CRC.
- **Services** : NFS, SMB/CIFS, SSH, Rsync… en cours (vert) ou arrêtés (gris). Un clic ouvre la fiche du service.
- **Débits réseau** : download et upload de chaque interface.
- **Onduleur** : comme les cartes NAS et Proxmox, si un onduleur est suivi par **Network UPS Tools (NUT)**.
- **Sauvegardes HA** : les sauvegardes de Home Assistant envoyées sur OMV par un partage réseau du Supervisor (**Paramètres › Système › Stockage**, usage « Sauvegarde »). La carte affiche la dernière sauvegarde complète (âge et taille), le nombre de sauvegardes et l'espace occupé, l'état du partage (monté ou non) et la prochaine sauvegarde automatique, ou la date du dernier échec d'envoi. Le partage est reconnu par son serveur (option `ip` ou adresse de l'intégration), sinon par son chemin d'export `/export/…` s'il est le seul. Le voyant **Backup** passe au rouge après un échec, si le partage n'est pas monté, ou sans sauvegarde complète depuis `backup_warn_days` jours. Il faut un compte administrateur.
- **Actions** : **Redémarrer**, **Veille** et **Éteindre** quand OMV est allumé, **Allumer** quand il est éteint (option `power_on` : Wake on LAN, prise ou script). Chaque bouton demande **un second clic dans les 5 secondes**.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `device` | Appareil OpenMediaVault, s'il y en a plusieurs | le premier |
| `title`, `icon`, `icon_color` | En-tête | `OpenMediaVault`, `mdi:nas` |
| `ip` | Adresse IP affichée | adresse de l'intégration |
| `power_on` | Allumage quand OMV est éteint (bouton Wake on LAN, prise, script) | — |
| `net_max` | Pleine échelle des barres réseau (Mbit/s) | `1000` |
| `temp_warn`, `temp_alert` | Seuils de température des disques et du processeur (°C) | `45`, `55` |
| `ups_device`, `ups_name`, `ups` | Onduleur NUT (appareil, nom, capteurs) | le premier trouvé |
| `show_system`, `show_storage`, `show_disks`, `show_services`, `show_network`, `show_actions`, `show_ups` | Afficher chaque section, et les boutons | `true` |
| `collapse_ups` | Section Onduleur repliée au premier affichage ; le bouton ⌄ de l'en-tête la replie ou la déplie, et la carte s'en souvient | `false` |
| `show_backups` | Section **Sauvegardes HA** et voyant **Backup** | `true` |
| `backup_warn_days` | Jours sans sauvegarde complète sur ce NAS avant l'alerte (orange, voyant rouge) | `8` |
| `backup_agent` | Agent de sauvegarde à suivre, ou liste d'agents (ex. `hassio.Backups`, `synology_dsm.<numéro de série>`) | détecté |
| `theme` | `v2`, `auto` ou `ha` | `v2` |

```yaml
type: custom:serveur-ha-omv-card
title: NAS maison
power_on: button.wake_on_lan_00_11_22_33_44_55
show_ups: false
```

## Carte Routeur ASUS — `custom:serveur-ha-asus-card`

```yaml
type: custom:serveur-ha-asus-card
```

La carte lit les capteurs de l'intégration **[AsusRouter](https://github.com/Vaskivskyi/ha-asusrouter)** (HACS), pour les routeurs ASUS (firmware ASUS ou Asuswrt-Merlin) :

1. HACS › chercher **AsusRouter** › Télécharger, puis redémarrer Home Assistant ;
2. **Paramètres › Appareils et services › Ajouter une intégration › AsusRouter** : adresse du routeur et compte administrateur.

Tout est ensuite détecté :

- **En-tête** : modèle, version du firmware, adresse IP du routeur, voyants **Internet** (vert ou rouge), **Internet bloqué** et **Mise à jour**.
- **Système** : uptime, firmware (à jour ou nouvelle version), charge moyenne (1, 5 et 15 min), jauges **CPU** (avec chaque cœur), **RAM** (Mo utilisés sur le total) et températures du processeur et des radios Wi-Fi (orange à 80 °C, rouge à 95 °C).
- **Internet** : connexion, IP publique, débits download et upload, volume échangé depuis le démarrage du routeur.
- **Wi-Fi** : bandes 2,4 et 5 GHz (activées ou non, nombre d'appareils, SSID au survol), réseaux invités actifs. **Débits par bande** déplie les débits en réception et en envoi par bande et en filaire. Seul le SSID est lu : le mot de passe du Wi-Fi, que l'intégration expose, n'est jamais affiché.
- **Ports** : port WAN sur sa ligne, puis les ports LAN par lignes de 4 (8 ports : 2 lignes), connectés à 1 Gbit/s (vert), 100 Mbit/s (orange) ou déconnectés.
- **Appareils connectés** : nombre total, en Wi-Fi 2,4 GHz, 5 GHz, filaire et sur le réseau invités. La liste est repliée : **Voir les appareils** déplie les dernières connexions et la liste complète (nom, adresse IP, connexion, depuis quand), **Réduire** la replie. Un clic sur une tuile (Wi-Fi 2,4 GHz, 5 GHz, filaire) n'affiche que ces appareils.
- **VPN** : clients et serveurs OpenVPN ou WireGuard actifs, contrôle parental.
- **Actions** : **Redémarrer**, **Redémarrer le Wi-Fi**, **Actualiser les appareils**, allumer ou éteindre les **LED**. Chaque bouton demande **un second clic dans les 5 secondes**.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `source` | `auto`, `asus` ou `openwrt` | `auto` (ASUS s'il existe, sinon OpenWrt) |
| `device` | Routeur, s'il y en a plusieurs | le premier |
| `title`, `icon`, `icon_color` | En-tête | modèle du routeur, `mdi:router-wireless` |
| `ip` | Adresse IP affichée | adresse du routeur |
| `wan_max` | Pleine échelle des barres Internet (Mbit/s, le débit de l'abonnement) | `1000` |
| `wifi_max` | Pleine échelle des barres Wi-Fi et filaire (Mbit/s) | `300` |
| `temp_warn`, `temp_alert` | Seuils de température (°C) | `80`, `95` |
| `latest` | Dernières connexions affichées (0 = aucune) | `5` |
| `show_system`, `show_internet`, `show_wifi`, `show_ports`, `show_clients`, `show_vpn`, `show_services`, `show_actions` | Afficher chaque section, et les boutons | `true` |
| `theme` | `v2`, `auto` ou `ha` | `v2` |

```yaml
type: custom:serveur-ha-asus-card
title: Box internet
wan_max: 500
latest: 0
```

### Routeur OpenWrt

La même carte affiche un routeur **OpenWrt**. Deux sources, à utiliser seules ou ensemble :

| | Intégration [OpenWrt](https://github.com/FaserF/ha-openwrt) (FaserF) | Script du dépôt (ci-dessous) |
| --- | --- | --- |
| Uptime, version, charge, RAM, IP publique, Wi-Fi, nombre d'appareils | oui | oui |
| Mise à jour d'OpenWrt, boutons **Redémarrer** et **Reconnecter Internet** (deux clics) | oui | non |
| Débits, ports, liste des appareils, VPN WireGuard, services AdGuard Home et Unbound | non | oui |

Quand les deux sont présents, la carte prend les mesures du script et ajoute les boutons et la mise à jour de l'intégration. Avec l'intégration, il n'y a rien à régler : l'ajouter dans Home Assistant suffit.

**Script** : installé sur le routeur, il donne son état, et l'intégration **REST** de Home Assistant le lit. Il ne fait que lire, ne répond qu'à l'adresse de Home Assistant et n'envoie jamais les mots de passe Wi-Fi ni les clés WireGuard.

1. Copier [`openwrt/ha-routeur`](openwrt/ha-routeur) sur le routeur, puis indiquer l'adresse de Home Assistant (ici `192.168.1.50`) :

   ```sh
   scp -O openwrt/ha-routeur root@192.168.1.1:/www/cgi-bin/ha-routeur
   ssh root@192.168.1.1 "chmod 755 /www/cgi-bin/ha-routeur; echo HA_IP=192.168.1.50 > /etc/ha-routeur.conf; printf '/www/cgi-bin/ha-routeur\n/etc/ha-routeur.conf\n' >> /etc/sysupgrade.conf"
   ```

2. Copier [`openwrt/routeur_openwrt.yaml`](openwrt/routeur_openwrt.yaml) dans `/config/packages/`, y mettre l'adresse du routeur, puis redémarrer Home Assistant.

La carte trouve alors les capteurs `sensor.openwrt_…` toute seule : système (CPU, RAM, stockage, température), Internet et débits, Wi-Fi, ports, appareils connectés, VPN WireGuard, et services **AdGuard Home** et **Unbound** s'ils sont sur le routeur. Les débits apparaissent à la deuxième lecture (30 s). Les appareils filaires sont ceux que le routeur a vus récemment.

## Carte Freebox — `custom:serveur-ha-freebox-card`

Pour la Freebox, avec l'intégration officielle **Freebox** de Home Assistant (**Paramètres › Appareils et services › Ajouter une intégration › Freebox**, puis accepter l'accès sur l'écran de la Freebox). Les capteurs sont trouvés tout seuls.

```yaml
type: custom:serveur-ha-freebox-card
```

- **Voyants** : Internet, Wi-Fi, appels manqués, RAID dégradé.
- **Internet** : connexion, IP publique, type de connexion et uptime, lus sur le suivi de la Freebox quand l'intégration le fournit.
- **Débits** en temps réel (download et upload), convertis en Mbit/s.
- **Test de débit** : si l'intégration **Speedtest.net** ou **Speedtest CLI** est installée, débits mesurés, ping, opérateur et heure de la mesure.
- **Système** : températures de la Freebox, espace des disques, état du RAID.
- **Wi-Fi** : état, avec un bouton pour l'activer ou le couper (deux clics).
- **Téléphone** : appels manqués, avec un bouton « Marquer comme lus ».
- **Appareils connectés** : nombre d'appareils présents, liste dépliable.
- **Actions** : redémarrer la Freebox (deux clics).

| Option | Rôle | Défaut |
| --- | --- | --- |
| `device` | Freebox (appareil de l'intégration Freebox), si vous en avez plusieurs | la première |
| `title`, `icon`, `icon_color` | Titre, icône et sa couleur | modèle de la Freebox |
| `wan_max` | Pleine échelle des barres de débit, en Mbit/s (débit de l'abonnement) | `1000` |
| `download`, `upload`, `wifi` | Débit descendant, débit montant et interrupteur Wi-Fi de la Freebox | trouvés seuls (identifiants en anglais, français ou polonais) |
| `speedtest_download`, `speedtest_upload`, `speedtest_ping` | Capteurs du test de débit | ceux de Speedtest trouvés seuls |
| `tracker` | Suivi de la Freebox (IP publique, uptime, type de connexion) | trouvé seul |
| `temp_warn`, `temp_alert` | Seuils orange et rouge des températures, en °C | `70`, `85` |
| `show_connection`, `show_rates`, `show_speedtest`, `show_system`, `show_wifi`, `show_phone`, `show_clients`, `show_actions` | Afficher chaque section | `true` |
| `theme` | Couleurs de la carte | `v2` |

## Carte Livebox — `custom:serveur-ha-livebox-card`

Pour la Livebox d'Orange, avec l'intégration **Livebox** de cyr-ius ([hass-livebox-component](https://github.com/cyr-ius/hass-livebox-component), par le Marketplace ou HACS), ajoutée dans **Paramètres › Appareils et services** avec le mot de passe admin de la Livebox. Les capteurs sont trouvés tout seuls.

```yaml
type: custom:serveur-ha-livebox-card
```

- **Voyants** : Internet, Wi-Fi, appels manqués, DNS dynamique en erreur.
- **Internet** : connexion, IP publique, type de lien (GPON, VDSL…), uptime, accès à distance s'il est activé.
- **Débits** en temps réel (download et upload), en Mbit/s. Sur une Livebox fibre, ils sont calculés à partir des compteurs « Fibre reçu » et « Fibre émis » : il faut deux relevés de l'intégration avant le premier affichage.
- **Test de débit** : si l'intégration **Speedtest.net** ou **Speedtest CLI** est installée, débits mesurés, ping, opérateur et heure de la mesure.
- **Ligne** : en fibre, puissance optique reçue (verte de −8 à −27 dBm) et émise, état ONU, température ; en xDSL, débits de synchronisation.
- **Wi-Fi** et **Wi-Fi invité** : état, avec un bouton pour activer ou couper chacun (deux clics).
- **Téléphone** : appels manqués, liste dépliable des numéros et de l'heure, bouton « Effacer les appels ».
- **Appareils connectés** : clients Wi-Fi et filaires, nombre d'appareils présents, liste dépliable (Wi-Fi, Wi-Fi invité ou Ethernet, signal Wi-Fi si les capteurs par client sont activés).
- **Détails** (dépliable) : baux DHCP, redirections de ports, dernier redémarrage, état de chaque DNS dynamique, débits de chaque interface (LAN, Wi-Fi…).
- **Autres capteurs** : ceux listés dans l'option `entities`.
- **Actions** : faire sonner le téléphone (masquable avec `show_ring: false`), redémarrer la Livebox (deux clics).

L'uptime vient du capteur « Durée de fonctionnement » de l'intégration (désactivé par défaut) ou, à défaut, de la date du dernier démarrage.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `device` | Livebox (appareil de l'intégration Livebox), si vous en avez plusieurs | la première |
| `title`, `icon`, `icon_color` | Titre, icône et sa couleur | modèle de la Livebox |
| `wan_max` | Pleine échelle des barres de débit, en Mbit/s (débit de l'abonnement) | `1000` |
| `download`, `upload` | Capteurs de débit descendant et montant à afficher à la place des compteurs de la fibre | compteurs de la fibre |
| `speedtest_download`, `speedtest_upload`, `speedtest_ping` | Capteurs du test de débit | ceux de Speedtest trouvés seuls |
| `entities` | Autres capteurs à afficher : identifiants, ou `{ entity, name }` | aucun |
| `show_connection`, `show_rates`, `show_speedtest`, `show_line`, `show_wifi`, `show_phone`, `show_clients`, `show_details`, `show_actions` | Afficher chaque section | `true` |
| `show_ring` | Bouton « Faire sonner le téléphone » | `true` |
| `theme` | Couleurs de la carte | `v2` |

## Carte Réseau — `custom:serveur-ha-ping-card`

```yaml
type: custom:serveur-ha-ping-card
```

La carte reprend tous les appareils suivis par l'intégration **Ping (ICMP)** de Home Assistant (une entrée par appareil, dans Paramètres › Appareils et services › Ajouter une intégration › Ping). Rien à configurer : elle les trouve toute seule.

- **En-tête** : nombre d'appareils, voyant **Tout en ligne** ou **N hors ligne**.
- **Résumé** : appareils en ligne, hors ligne, latence moyenne et nombre d'appareils qui perdent des paquets.
- **Hors ligne** : les appareils injoignables, en haut de la carte. La section est **repliée**, avec leur nombre en rouge ; un clic sur la flèche affiche chaque appareil et la durée depuis la coupure.
- **Groupes** : Réseau, Serveurs, Imprimantes, Multimédia, Téléphones et ordinateurs, Domotique, d'après le nom de chaque appareil (ou par pièce). Chaque groupe est **replié** : un point par appareil (vert, rouge si hors ligne) et le compte en ligne ; un clic déplie les appareils, avec leur latence moyenne (orange à 20 ms, rouge à 100 ms) et la perte de paquets. Le survol donne l'adresse IP, la latence maximale et la gigue ; un clic ouvre la fiche de l'appareil.
- **Routeur** : avec un routeur OpenWrt (script de la [carte Routeur](#routeur-openwrt)) ou ASUS (AsusRouter), chaque appareil indique sa connexion : **2,4 GHz**, **5 GHz** ou **Filaire**. Un appareil connecté au Wi-Fi qui ne répond pas au ping (téléphone en veille) est orange « sans réponse au ping » au lieu de rouge. Le groupe **Non suivis par Ping** liste les appareils que le routeur voit et que Ping ne teste pas.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title`, `icon`, `icon_color` | En-tête | `Réseau`, `mdi:lan` |
| `group_by` | `auto` (par type d'appareil), `area` (par pièce) ou `none` (une seule liste) | `auto` |
| `expanded` | Groupes dépliés à l'ouverture | `false` |
| `warn_ms`, `alert_ms` | Latence moyenne orange, rouge (ms) | `20`, `100` |
| `exclude` | Appareils à ignorer (noms, entités ou adresses IP) | — |
| `standby` | Appareils **éteints volontairement** (entités, noms ou adresses IP) : quand ils ne répondent pas, ils sont gris « Éteint » au lieu de rouge, et ne comptent pas dans les hors ligne | — |
| `standby_groups` | Groupes entiers éteints volontairement : `net`, `srv`, `print`, `media`, `mobile`, `home`. Comme `standby`, l'effet ne se voit que quand un appareil ne répond pas ; les groupes sont les types d'appareils, même avec `group_by: area` ou `none` | — |
| `router` | Connexion de chaque appareil d'après le routeur | `true` |
| `show_untracked` | Groupe « Non suivis par Ping » | `true` |
| `theme` | `v2`, `auto` ou `ha` | `v2` |

```yaml
type: custom:serveur-ha-ping-card
group_by: area
exclude:
  - Téléphone invité
  - 192.168.1.150
standby_groups:
  - print
standby:
  - binary_sensor.192_168_1_30
  - PC portable
```

Un appareil éteint volontairement qui se rallume redevient vert, comme les autres. S'il ne répond pas, il reste dans son groupe, en gris, et le voyant de la carte reste vert.

## Carte Zigbee et piles — `custom:serveur-ha-zigbee-card`

```yaml
type: custom:serveur-ha-zigbee-card
```

La carte reprend seule tous les appareils qui ont un **capteur de batterie en %** (ou un capteur binaire « batterie faible »), quelle que soit leur intégration, et tous les appareils **Zigbee** (Zigbee2MQTT ou ZHA), y compris ceux sur secteur. Les téléphones et tablettes de l'application Companion sont ignorés par défaut, puisque leur batterie se recharge.

- **En-tête** : nombre d'appareils et d'appareils à pile, voyant du **pont Zigbee2MQTT** (connecté ou déconnecté) et voyant **Tout va bien**, **N à surveiller** ou **N à traiter**.
- **Résumé** : appareils en ligne, piles faibles, la pile la plus faible (avec le nom de l'appareil), appareils au signal faible ou silencieux.
- **Hors ligne** : les appareils dont toutes les entités sont indisponibles, avec la durée depuis la coupure.
- **Piles à changer** (rouge, sous 15 %) et **Piles faibles** (orange, sous 30 %), avec une jauge, la pièce et la qualité du lien.
- **Signal faible ou silencieux** : qualité du lien Zigbee sous 50, ou aucune nouvelle depuis plus de 25 h (capteur *Last seen*).
- **Piles en bon état** et **Sur secteur** : le reste, en deux groupes repliés ; un clic déplie, les piles triées de la plus faible à la plus pleine. Un clic sur un appareil ouvre sa batterie.

Les capteurs **Linkquality** et **Last seen** de Zigbee2MQTT sont désactivés par défaut dans Home Assistant : activez-les sur les appareils qui vous intéressent pour voir le signal et la dernière nouvelle (pour *Last seen*, activez aussi `last_seen` dans les réglages de Zigbee2MQTT). Pour qu'un appareil Zigbee éteint apparaisse **hors ligne**, activez la *disponibilité* (availability) dans Zigbee2MQTT.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title`, `icon`, `icon_color` | En-tête | `Zigbee et piles`, `mdi:zigbee` |
| `source` | `all` (tous les appareils à pile et les appareils Zigbee) ou `zigbee` (Zigbee seulement) | `all` |
| `include_phones` | Inclure téléphones et tablettes (Companion App) | `false` |
| `warn`, `alert` | Pile orange, rouge en dessous de (%) | `30`, `15` |
| `lqi_warn` | Qualité du lien Zigbee orange en dessous de (0 à 255) | `50` |
| `silent_hours` | Appareil silencieux sans nouvelle depuis (heures) | `25` |
| `exclude` | Appareils à ignorer (noms ou entités) | — |
| `expanded` | Groupes « Piles en bon état » et « Sur secteur » dépliés à l'ouverture | `false` |
| `theme` | `v2`, `auto` ou `ha` | `v2` |

```yaml
type: custom:serveur-ha-zigbee-card
source: zigbee
warn: 40
exclude:
  - Télécommande invités
```

## Carte GitHub — `custom:serveur-ha-github-card` *(bêta)*

```yaml
type: custom:serveur-ha-github-card
user: Marlboro62
```

Les **issues** et **pull requests** ouvertes sur tous les dépôts publics d'un compte (ou d'une organisation) GitHub, lues directement par la carte avec la recherche de GitHub : **ni jeton, ni intégration**.

- **En-tête** : nombre d'éléments ouverts, et voyant rouge **« N nouvelles »** pour ce qui a été ouvert depuis votre dernière visite.
- **Résumé** : issues ouvertes, pull requests ouvertes, nouvelles, dépôts concernés.
- **Un groupe par dépôt**, les dépôts avec du nouveau en premier : titre, numéro, auteur, âge, dernière activité, étiquettes (bug, demande…) et nombre de commentaires. Un clic ouvre l'élément sur GitHub, dans un nouvel onglet. Les pull requests en brouillon sont grisées.
- **Tout marquer comme vu** : les nouvelles redeviennent normales. La date de la dernière visite est gardée dans le navigateur (chaque appareil a la sienne).

Sans jeton, GitHub accepte **10 recherches par minute** depuis une même adresse : la carte relit GitHub toutes les 10 minutes (option `refresh`, 5 minutes au moins), et toutes les cartes d'une même page partagent la même lecture. Si la limite est atteinte, la carte garde la dernière liste et indique l'heure du prochain essai. Seuls les **dépôts publics** sont lus.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `user` | Compte ou organisation GitHub suivi | — |
| `types` | `all` (issues et PR), `issues` ou `prs` | `all` |
| `exclude` | Dépôts à ignorer (ex. une copie d'un autre dépôt) | — |
| `repos` | Dépôts à suivre, les autres sont ignorés (vide = tous) | — |
| `hide_bots` | Masquer ce qu'ouvrent les robots (`github-actions[bot]`, `dependabot[bot]`…) | `true` |
| `exclude_authors` | Auteurs à masquer | — |
| `refresh` | Minutes entre deux lectures de GitHub (5 au moins) | `10` |
| `max_items` | Nombre d'éléments affichés au plus | `50` |
| `expanded` | Dépôts dépliés à l'ouverture (sinon, seuls ceux avec du nouveau) | `true` |
| `show_labels` | Étiquettes des issues | `true` |
| `show_profile` | Ligne du profil sous l'en-tête : abonnés, abonnements, dépôts publics, étoiles et gists publics. Les capteurs de l'[intégration GitHub](https://www.home-assistant.io/integrations/github) de Home Assistant sont utilisés s'ils sont activés (appareil au nom du compte), sinon la carte lit GitHub | `true` |
| `show_repos` | Section repliable « Mes dépôts » : chaque dépôt public avec ses étoiles, ses forks et sa dernière activité, triés par étoiles. Pour les dépôts suivis par l'intégration GitHub de Home Assistant, la dernière version et les téléchargements de ses fichiers joints s'ajoutent (GitHub ne compte que les fichiers joints aux releases). Les dépôts de `exclude` ne sont pas listés | `true` |
| `title`, `icon`, `icon_color`, `theme` | En-tête et couleurs | `GitHub`, `mdi:github`, `v2` |

```yaml
type: custom:serveur-ha-github-card
user: Marlboro62
types: issues
exclude:
  - default
  - brands
```

### Être prévenu sur son téléphone

La carte ne lit GitHub que lorsqu'un tableau de bord est ouvert. Pour une **notification**, même Home Assistant fermé, ajoutez un capteur REST (fichier de package, par exemple `/config/packages/github.yaml`, puis redémarrage) :

```yaml
rest:
  - resource: https://api.github.com/search/issues?q=user:Marlboro62+is:open+archived:false&sort=created&order=desc&per_page=5
    scan_interval: 600
    headers:
      Accept: application/vnd.github+json
    sensor:
      - name: GitHub ouverts
        unique_id: github_ouverts
        icon: mdi:github
        value_template: "{{ value_json.total_count }}"
        json_attributes:
          - items
```

puis une automatisation qui prévient à chaque nouvel élément (remplacez `notify.mobile_app_mon_telephone` par votre téléphone) :

```yaml
alias: GitHub – nouvelle issue ou pull request
triggers:
  - trigger: state
    entity_id: sensor.github_ouverts
    attribute: items
conditions:
  - condition: template
    value_template: >
      {% set new = trigger.to_state.attributes.get('items') or [] %}
      {% set old = (trigger.from_state.attributes.get('items') or []) if trigger.from_state else [] %}
      {{ new | count > 0 and new[0].id not in old | map(attribute='id') | list }}
actions:
  - variables:
      item: "{{ trigger.to_state.attributes['items'][0] }}"
  - action: notify.mobile_app_mon_telephone
    data:
      title: "GitHub : {{ 'pull request' if item.pull_request is defined else 'issue' }} sur {{ item.repository_url.split('/')[-1] }}"
      message: "#{{ item.number }} {{ item.title }} ({{ item.user.login }})"
      data:
        url: "{{ item.html_url }}"
        clickAction: "{{ item.html_url }}"
mode: queued
```

## Carte VPN WireGuard — `custom:serveur-ha-wireguard-card`

```yaml
type: custom:serveur-ha-wireguard-card
```

La carte lit les capteurs de l'intégration **WGDashboard Monitor** (HACS), qui suit un ou plusieurs serveurs [WGDashboard](https://github.com/donaldzou/WGDashboard). Tout est détecté :

- **En-tête** : interfaces WireGuard suivies, voyant du nombre de pairs connectés.
- **Résumé** : pairs connectés sur le total, nombre de serveurs, données reçues et envoyées par tous les pairs.
- **Serveurs** : un bloc par interface (ex. `wg0`), **replié** : un point par pair (vert s'il est connecté), le compte connectés / total et les pairs connectés. Un clic déplie tous les pairs : nom, dernier handshake (ou « vu il y a… »), adresse IP dans le VPN, données reçues et envoyées. L'adresse publique du pair (point d'accès) est donnée au survol ; un clic ouvre la fiche du pair.

Avec WGDashboard Monitor `0.6.0` ou plus récent, l'adresse publique et l'adresse IP dans le VPN ne s'affichent que pour les **administrateurs** de Home Assistant. Les autres comptes voient tout le reste.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title`, `icon`, `icon_color` | En-tête | `VPN WireGuard`, `mdi:vpn` |
| `expanded` | Serveurs dépliés à l'ouverture | `false` |
| `show_endpoint` | Afficher l'adresse publique des pairs sous leur nom (administrateurs seulement) | `false` |
| `names` | Noms des pairs dans la carte : `nom d'origine: nouveau nom` (ou `serveur/nom d'origine` pour un seul serveur) | — |
| `theme` | `v2`, `auto` ou `ha` | `v2` |

```yaml
type: custom:serveur-ha-wireguard-card
names:
  PL7aEobg: Téléphone de secours     # sur tous les serveurs
  wg0/Telephone: Mon téléphone   # seulement sur wg0
```

Les pairs sans nom dans WGDashboard apparaissent sous leur identifiant (ex. `PL7aEobg`) : `names` les renomme dans la carte, sans rien changer à WGDashboard ni aux entités. Le nom d'origine reste visible au survol.

## Carte Serveurs Glances — `custom:serveur-ha-glances-card`

```yaml
type: custom:serveur-ha-glances-card
```

La carte reprend tous les serveurs suivis par l'intégration **Glances** de Home Assistant ([Glances](https://github.com/nicolargo/glances) lancé en mode web, `glances -w`, sur chaque machine). Tout est détecté, en français comme en anglais :

- **En-tête** : serveurs suivis, voyant **Tout va bien** ou **N à surveiller** (CPU à 90 %, RAM à 92 %, disque à 90 %, température rouge ou serveur injoignable).
- **Une ligne par serveur**, repliée : nom, durée depuis le démarrage, et pastilles **CPU**, **RAM**, **Disque** (le plus rempli) et **Température** du processeur, en vert, orange ou rouge.
- **Un clic déplie le serveur** : uptime, charge, processus et threads (conteneurs Docker si Glances les suit), jauges CPU, RAM (Go utilisés sur le total), swap et GPU, chaque **disque** par point de montage (`/`, `/mnt/data`…), toutes les **températures** du plus chaud au plus froid, les **ventilateurs** qui tournent et les **débits réseau** de chaque interface.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title`, `icon`, `icon_color` | En-tête | `Serveurs Glances`, `mdi:monitor-dashboard` |
| `expanded` | Serveurs dépliés à l'ouverture | `false` |
| `temp_warn`, `temp_alert` | Température orange, rouge (°C) | `70`, `85` |
| `net_max` | Pleine échelle des barres réseau (Mbit/s) | `1000` |
| `theme` | `v2`, `auto` ou `ha` | `v2` |

## Carte Serveurs multimédia — `custom:serveur-ha-media-card`

```yaml
type: custom:serveur-ha-media-card
```

La carte reprend tous les serveurs des intégrations **Plex**, **Jellyfin** et **Emby** de Home Assistant (Emby native, ou l'intégration communautaire [Emby for Home Assistant](https://github.com/troykelly/homeassistant-emby), domaine `embymedia`), sans rien configurer :

- **En-tête** : serveurs trouvés et voyant **N en lecture** ou **Aucune lecture**.
- **Un bloc par serveur** : nom, version, voyant **Mise à jour** quand une nouvelle version est disponible, et nombre de lectures en cours.
- **Chaque lecture en cours** : jaquette, titre (série et épisode `S02E04`, artiste et album, ou film), utilisateur, lecteur, type de média, barre d'avancement avec le temps écoulé et la durée. En pause, l'icône passe en orange.
- **Bibliothèques** : nombre de films, séries, morceaux… (Plex : capteurs `Library` désactivés par défaut, à activer dans l'intégration ; `embymedia` : totaux du serveur, films, séries, épisodes, morceaux, albums et artistes).
- **Lecteurs** : liste dépliable des lecteurs connus, en vert quand ils sont joignables.

- **Commandes de lecture** sous chaque lecture : ⏮ précédent, −10 s, lecture/pause, +30 s, ⏭ suivant, arrêt. Seules les commandes que le lecteur accepte s'affichent.
- **Volume** : couper ou remettre le son, baisser et monter le volume, avec le niveau affiché.
- **Détails** (bouton ⓘ) : résumé, classification, bibliothèque, utilisateur, lecteur, application, volume et durée, selon ce que fournissent l'intégration et le lecteur.
- **Parcourir et lancer** : un clic sur une bibliothèque (**Films**, **Séries TV**, **Musique**) liste son contenu, avec une recherche et les jaquettes. Ouvrez une série, puis une saison ; le bouton ▶ lance la lecture sur le lecteur choisi (**Lire sur**). Un clic sur une jaquette ouvre sa **fiche** (grande jaquette, titre, année, bouton Lire). Home Assistant ne fournit pas le résumé d'un film qui n'est pas en lecture : il apparaît dans **Détails** une fois la lecture lancée. Il faut qu'au moins un lecteur soit disponible : ouvrez Plex sur la TV. Sans les capteurs `Library` de Plex, un bouton **Bibliothèques** donne la liste des bibliothèques du serveur.
- **Minuterie de veille** (bouton ⏳, avec l'option `sleep_timer`) : 15, 30, 45, 60 ou 90 min, temps restant affiché et bouton Annuler.

Un clic sur une lecture, une bibliothèque ou un lecteur ouvre sa fiche dans Home Assistant (lecture, pause, volume).

> **Plex sur une TV ou une box Android** : le lecteur Plex de la TV n'accepte souvent aucune commande depuis Home Assistant. La carte cherche alors toute seule le lecteur de l'appareil qui porte **le même nom** (par exemple `media_player.smart_tv_pro`, de l'intégration Android TV ou Google Cast) et lui envoie les commandes. Si les noms diffèrent, indiquez la correspondance avec `control_players` :
>
> ```yaml
> type: custom:serveur-ha-media-card
> control_players:
>   media_player.plex_plex_for_android_tv_salon: media_player.tv_salon
> ```

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title`, `icon`, `icon_color` | En-tête | `Serveurs multimédia`, `mdi:play-box-multiple` |
| `show_libraries` | Afficher les bibliothèques | `true` |
| `show_clients` | Liste dépliable des lecteurs | `true` |
| `show_controls` | Commandes de lecture sous chaque lecture | `true` |
| `control_players` | Lecteur de session → lecteur qui commande l'appareil | trouvé d'après le nom |
| `show_volume` | Volume et coupure du son | `true` |
| `volume_step` | Pas des boutons − et + (en %) | `5` |
| `sleep_timer` | Minuteur (`timer.…`) de la minuterie de veille | aucun |
| `sleep_player` | Lecteur concerné par la minuterie | toutes les lectures |
| `sleep_durations` | Durées proposées, en minutes | `[15, 30, 45, 60, 90]` |
| `show_details` | Bouton Détails | `true` |
| `browse` | Clic sur une bibliothèque : lister son contenu et lancer la lecture | `true` |
| `browse_player` | Lecteur choisi par défaut pour lancer la lecture | celui en lecture, sinon le premier disponible |
| `theme` | `v2`, `auto` ou `ha` | `v2` |

### Minuterie de veille

La carte lance un **minuteur** de Home Assistant ; une automatisation arrête la lecture quand il se termine. La minuterie continue même si le tableau de bord est fermé.

1. Créez le minuteur : **Paramètres › Appareils et services › Entrées › Créer une entrée › Minuteur**, par exemple « Veille TV » (`timer.veille_tv`).
2. Créez l'automatisation :

   ```yaml
   alias: Minuterie de veille de la TV
   triggers:
     - trigger: event
       event_type: timer.finished
       event_data:
         entity_id: timer.veille_tv
   actions:
     - action: media_player.media_pause
       target:
         entity_id: media_player.tv_salon
   mode: single
   ```

   Remplacez `media_pause` par `turn_off` pour éteindre la TV.
3. Dans la carte :

   ```yaml
   type: custom:serveur-ha-media-card
   sleep_timer: timer.veille_tv
   sleep_player: media_player.tv_salon
   ```

### Ce que la carte ne peut pas régler

Les **sous-titres**, la **piste audio** (français AAC stéréo…), la **qualité**, la **vitesse de lecture** et le **mode d'affichage** ne sont proposés ni par l'intégration Plex de Home Assistant ni par Google Cast : aucune action de Home Assistant ne permet de les changer. Réglez-les dans l'application Plex ou avec sa télécommande. Pour la même raison, la carte n'affiche pas le débit ni les codecs.

## Carte Filtrage DNS — `custom:serveur-ha-dns-card`

```yaml
type: custom:serveur-ha-dns-card
```

Compatible avec les intégrations **AdGuard Home** et **Pi-hole** de Home Assistant (Pi-hole 5 et 6), en français comme en anglais. Plusieurs serveurs, même de types différents, s'affichent en **onglets**, avec la part bloquée de chacun. Deux serveurs au même nom d'appareil (« AdGuard Home ») prennent le nom de leurs entités (`dns_adguard_home_principal` → « Principal »).

- **En-tête** : nombre de serveurs, voyants **Protection** (rouge si un serveur ne filtre plus) et **Mise à jour**.
- **Anneau** : part des requêtes bloquées, état de la protection, requêtes, requêtes bloquées et temps de réponse (AdGuard Home).
- **Détails**, selon ce que fournit le serveur : contrôle parental, navigation et recherches sécurisées (AdGuard Home) ; clients actifs, domaines bloqués, requêtes en cache et transférées, domaines uniques (Pi-hole).
- **Réglages** : un clic active ou coupe un interrupteur (filtrage, contrôle parental, navigation sécurisée, recherche sécurisée, journal). **Couper la protection** (AdGuard Home) ou **le blocage** (Pi-hole) demande **un second clic dans les 5 secondes**. Pi-hole : tuiles **Pause 5 min** et **Pause 30 min**.
- **Mise à jour** : version installée ou version disponible (Core, FTL et Web pour Pi-hole).

> Quand la protection d'AdGuard Home change d'état, l'intégration peut afficher quelques secondes **Filtrage** et **Journal des requêtes** comme désactivés : ils reviennent seuls au rafraîchissement suivant. Vérifiez dans AdGuard Home avant de les réactiver.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title`, `icon`, `icon_color` | En-tête | AdGuard Home, Pi-hole ou Filtrage DNS |
| `servers` | Serveurs affichés, dans cet ordre : appareils, ou `{ device, name }` | tous |
| `pause_minutes` | Pauses Pi-hole proposées (minutes) | `[5, 30]` |
| `show_stats`, `show_details`, `show_switches`, `show_update` | Afficher chaque partie | `true` |
| `theme` | `v2`, `auto` ou `ha` | `v2` |

## Carte Serveurs Linux — `custom:serveur-ha-linux-card`

```yaml
type: custom:serveur-ha-linux-card
```

Elle affiche les serveurs suivis par **[Linux Update Dashboard](https://github.com/TheDuffman85/linux-update-dashboard)** (Debian, Ubuntu, Raspberry Pi OS, Fedora, Arch…), une application qui vérifie les mises à jour de vos machines par SSH. Voir le [tutoriel sur le forum HACF](https://forum.hacf.fr/t/tuto-linux-update-dashboard-gerer-et-centraliser-les-mises-a-jour-de-vos-serveurs-linux-sous-ha/77620).

**Prérequis** : dans Linux Update Dashboard, **Settings → Notifications → MQTT**, activez l'option **Home Assistant**. Chaque serveur devient une entité `update.*` dans Home Assistant (intégration MQTT), que la carte **détecte toute seule**. Aucune autre carte (Mushroom, auto-entities, card-mod) n'est nécessaire.

- **En-tête** : nombre de serveurs, voyants **Sécurité**, **Redémarrage** et **Injoignable**.
- **Un bloc par serveur**, trié par urgence (sécurité, puis nombre de mises à jour) : système et version, noyau, durée d'allumage, mises à jour en attente, dont **sécurité** (rouge) et **retenues**, **redémarrage requis**, serveur **injoignable** (avec l'heure du dernier contact), mise à jour **en cours**.
- **Paquets** : la flèche déplie la liste des paquets en attente, version actuelle → nouvelle version (40 au plus).
- **Mettre à jour** : installe les mises à jour du serveur, avec **un second clic dans les 5 secondes** pour confirmer. Le bouton n'apparaît que si les commandes MQTT sont activées dans Linux Update Dashboard.
- **Application** : signale une nouvelle version de Linux Update Dashboard lui-même.
- Un clic sur un serveur ouvre la fiche de l'entité dans Home Assistant.

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title`, `icon`, `icon_color` | En-tête | Serveurs Linux, `mdi:linux` |
| `entities` | Serveurs affichés, dans cet ordre (entités `update.*`) | tous, détectés |
| `exclude` | Entités à masquer | — |
| `show_uptodate` | Afficher aussi les serveurs à jour | `true` |
| `show_os`, `show_packages`, `show_actions`, `show_app` | Système et noyau, liste des paquets, bouton Mettre à jour, mise à jour de l'application | `true` |
| `theme` | `v2`, `auto` ou `ha` | `v2` |

*Idée de [@cob94440](https://github.com/cob94440).*

## Support

Questions et problèmes : uniquement via les [issues GitHub](https://github.com/Marlboro62/serveur-ha-card/issues).

## Voir aussi

[Carte OPNsense](https://github.com/Marlboro62/opnsense-card) · [Carte Onduleur UPS](https://github.com/Marlboro62/onduleur-ups-card) · [Carte Enedis Linky New](https://github.com/Marlboro62/content-card-linky-new) · [Cartes Linky Énergie](https://github.com/Marlboro62/linky-energie-cards)

## Licence

AGPL-3.0 (versions publiées avant le 12/12/2026 : MIT). Idées et propositions : [@WarC0zes](https://forum.hacf.fr/u/warc0zes/summary) (forum HACF).

## Nom du projet et forks

Ce dépôt est la seule source officielle de **Cartes Serveur HA** (releases, HACS, support),
maintenu par [Marlboro62](https://github.com/Marlboro62).

La licence AGPL-3.0 autorise à copier, modifier et redistribuer le code, à condition de rester sous AGPL-3.0, de publier le code source de la version modifiée (y compris pour un service accessible par le réseau) et de conserver les mentions de copyright. Si vous publiez une version modifiée :

- gardez les mentions de copyright du fichier [`LICENSE`](https://github.com/Marlboro62/serveur-ha-card/blob/main/LICENSE) (© Marlboro62) ;
- **donnez-lui un autre nom** et d'autres types de carte (`custom:serveur-ha-card` et `custom:serveur-ha-…-card` sont ceux de ce dépôt) :
  Home Assistant ne peut pas charger deux cartes du même type, et personne ne doit confondre les deux versions dans HACS ;
- ne la présentez pas comme la version officielle et n'orientez pas vers ce dépôt les demandes
  de support qui concernent votre version.

Une correction ou une idée ? Les **pull requests** et les **issues** sont les bienvenues ici :
elles profitent à tous les utilisateurs.
