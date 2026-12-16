# 📡 OpenBTS-GSM-SDR-USRP-B210

### Déploiement d'un réseau GSM expérimental et étude des performances radio avec OpenBTS et USRP B210

![GSM](https://img.shields.io/badge/Network-GSM%202G-blue)
![SDR](https://img.shields.io/badge/SDR-USRP%20B210-orange)
![OpenBTS](https://img.shields.io/badge/Software-OpenBTS-green)
![Docker](https://img.shields.io/badge/Environment-Docker-blue)
![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-purple)

**Projet académique réalisé à l'École Nationale des Sciences Appliquées de Tétouan (ENSA Tétouan)**  
Université Abdelmalek Essaâdi — Département Télécommunications  
Filière : Génie des Systèmes des Télécommunications et Réseaux (GSTR)  
Année universitaire : 2026–2027

---

## 📖 1. Présentation du projet

Ce projet consiste à déployer, configurer et expérimenter un réseau GSM privé à l'aide de **OpenBTS**, une solution open source permettant de mettre en œuvre une station de base GSM à partir d'une radio logicielle (*Software Defined Radio – SDR*).

La plateforme repose sur une **Ettus USRP B210**, équipée d'une antenne adaptée à la bande GSM 900 MHz. L'environnement logiciel est déployé dans une machine virtuelle Ubuntu sous VMware, avec Docker pour l'exécution de l'environnement OpenBTS.

L'objectif est de construire une infrastructure GSM expérimentale capable de prendre en charge l'enregistrement de terminaux mobiles, les appels vocaux et les échanges de SMS entre abonnés de test.

Au-delà de la mise en fonctionnement du réseau, le projet comprend une étude expérimentale des performances radio. Celle-ci porte notamment sur les pertes de propagation (*Path Loss*), le niveau de signal reçu, la qualité radio et l'influence de la distance et de l'environnement sur les communications.

## 🎯 2. Objectifs du projet

Les principaux objectifs sont :

- Comprendre l'architecture et le fonctionnement d'un réseau GSM 2G.
- Découvrir les principes de la radio logicielle et de la technologie SDR.
- Déployer OpenBTS avec une USRP B210.
- Configurer les services nécessaires au fonctionnement du réseau GSM.
- Enregistrer des terminaux mobiles sur le réseau expérimental.
- Établir des communications vocales entre deux abonnés.
- Tester le service SMS.
- Collecter et analyser les indicateurs de performances radio.
- Étudier l'affaiblissement de propagation (*Path Loss*).
- Comparer les résultats expérimentaux aux modèles théoriques de propagation.
- Identifier les contraintes techniques d'une plateforme GSM basée sur une SDR.

## 🏗️ 3. Architecture du système

### 3.1 Architecture fonctionnelle

```text
                 ENVIRONNEMENT VMWARE
                 ┌───────────────────────┐
                 │     Ubuntu Desktop    │
                 │                       │
                 │    Docker Container  │
                 │  ┌─────────────────┐  │
                 │  │     OpenBTS     │  │
                 │  │   GSM Base      │  │
                 │  │    Station      │  │
                 │  └────────┬────────┘  │
                 │           │           │
                 │  ┌────────┴────────┐  │
                 │  │                 │  │
                 │  ▼                 ▼  │
                 │ SIPAuthServe    SMQueue│
                 │ Abonnés          SMS  │
                 │                 │     │
                 │  ┌──────────────┐     │
                 │  │  Asterisk    │     │
                 │  │  SIP / Voix  │     │
                 │  └──────────────┘     │
                 │           │           │
                 │          UHD          │
                 └───────────┬───────────┘
                             │ USB 3.0
                             ▼
                       ┌───────────┐
                       │ USRP B210 │
                       │  SDR      │
                       └─────┬─────┘
                             │
                       Radio GSM 900
                             │
                  ┌──────────┴──────────┐
                  ▼                     ▼
              Téléphone 1           Téléphone 2
               Abonné 100            Abonné 200
```

### 3.2 Composants logiciels

| Composant | Fonction |
|---|---|
| OpenBTS | Implémentation de la station de base GSM |
| USRP B210 | Émission et réception des signaux radio |
| UHD | Pilotes et interface logicielle de l'USRP |
| Docker | Exécution de l'environnement OpenBTS |
| SIPAuthServe | Gestion de l'authentification et des abonnés |
| SMQueue | Gestion des messages SMS |
| Asterisk | Gestion de la téléphonie et du routage SIP |
| SQLite | Stockage des informations de configuration et des abonnés |
| Python | Automatisation, collecte et traitement des mesures |

### 3.3 Matériel utilisé

| Équipement | Description |
|---|---|
| Ordinateur | Machine hôte exécutant VMware |
| Machine virtuelle | Ubuntu Desktop |
| SDR | Ettus USRP B210 |
| Antenne | Antenne adaptée à la bande 900 MHz |
| Terminaux mobiles | Deux téléphones Android |
| Connexion SDR | USB 3.0 |

## ⚙️ 4. Environnement technique

- Système d'exploitation : Ubuntu Desktop.
- Virtualisation : VMware.
- Conteneurisation : Docker.
- Solution GSM : OpenBTS.
- Radio logicielle : Ettus USRP B210.
- Pilotes SDR : UHD.
- Bande expérimentale : GSM 900 MHz.
- Terminaux : deux téléphones Android.
- Services : SIPAuthServe, SMQueue et Asterisk.

## 🚀 5. Déploiement et configuration

Le déploiement est organisé en plusieurs étapes.

### Étape 1 — Préparation de l'environnement

- Installation et configuration d'Ubuntu dans VMware.
- Vérification des ressources matérielles et de l'espace disque.
- Installation de Docker.
- Préparation de l'accès USB à l'USRP B210.

### Étape 2 — Récupération de l'environnement OpenBTS

Téléchargement de l'image Docker :

```bash
sudo docker pull penthertz/openbts
```

Lancement du conteneur avec accès au périphérique USB :

```bash
sudo docker run -it --privileged \
  -v /dev/bus/usb:/dev/bus/usb \
  --network host \
  penthertz/openbts /bin/bash
```

### Étape 3 — Vérification de l'USRP B210

Vérification de la détection de l'équipement :

```bash
uhd_find_devices
```

Diagnostic détaillé :

```bash
uhd_usrp_probe
```

Ces commandes permettent de vérifier la communication entre UHD et l'USRP.

### Étape 4 — Démarrage des services OpenBTS

Les services nécessaires au fonctionnement de la plateforme sont démarrés :

- SIPAuthServe : gestion des abonnés.
- SMQueue : gestion des SMS.
- OpenBTS : fonctionnement de la station de base GSM.

Les processus et les journaux sont ensuite contrôlés afin de vérifier le bon démarrage de l'infrastructure.

### Étape 5 — Enregistrement des abonnés

Les abonnés de test sont enregistrés dans le registre OpenBTS à l'aide de l'outil `nmcli.py`.

Exemple de structure de commande :

```bash
./nmcli.py sipauthserve subscribers create \
  "Tel1" IMSI_TELEPHONE_1 100
```

```bash
./nmcli.py sipauthserve subscribers create \
  "Tel2" IMSI_TELEPHONE_2 200
```

Les identifiants IMSI utilisés doivent correspondre aux SIM de test autorisées.

### Étape 6 — Configuration d'Asterisk

Asterisk est utilisé pour gérer le routage des appels vocaux.

Les principaux fichiers de configuration sont :

- `/etc/asterisk/sip.conf`
- `/etc/asterisk/extensions.conf`

La configuration permet de définir les comptes SIP et les règles de routage entre les abonnés de test.

### Étape 7 — Configuration et test des SMS

Le service SMQueue est utilisé pour la gestion des messages.

La base SQLite permet notamment de consulter les paramètres du service.

Les tests consistent à vérifier l'envoi et la réception de messages entre les deux terminaux.

### Étape 8 — Vérification du réseau

Après le démarrage des services et l'enregistrement des abonnés, les téléphones sont utilisés pour vérifier :

- La détection du réseau expérimental.
- L'enregistrement des abonnés.
- L'établissement des appels.
- L'envoi et la réception des SMS.

> Les commandes détaillées et les fichiers de configuration doivent être adaptés à la version de l'image OpenBTS utilisée.

## 📞 6. Validation fonctionnelle

Les premiers essais ont permis de valider les principales fonctionnalités de la plateforme.

| Fonctionnalité | Résultat |
|---|---|
| Détection de l'USRP B210 | Validée |
| Démarrage d'OpenBTS | Validé |
| Enregistrement de deux terminaux | Validé |
| Attribution des abonnés 100 et 200 | Validée |
| Appel vocal 100 → 200 | Fonctionnel |
| Appel vocal 200 → 100 | Fonctionnel |
| Échange de SMS | Fonctionnel |

Ces tests confirment le fonctionnement de base du réseau GSM expérimental.

## 📊 7. Étude paramétrique des performances radio

Après la validation fonctionnelle, le projet s'oriente vers une étude quantitative des performances radio.

L'objectif est d'observer l'influence des conditions de propagation sur le fonctionnement du réseau GSM.

### 7.1 Paramètres étudiés

| Paramètre | Description |
|---|---|
| RXLEV | Niveau du signal reçu par le mobile |
| RXQUAL | Indicateur de qualité de réception GSM |
| SNR | Rapport signal sur bruit |
| FER | Taux de trames effacées |
| TXPWR | Puissance d'émission du mobile, selon les données disponibles |
| Timing Advance | Ajustement temporel de transmission du mobile |
| Path Loss | Affaiblissement de propagation |

La disponibilité de chaque indicateur dépend des données exposées par le téléphone, OpenBTS et les outils de collecte.

### 7.2 Influence de la distance

L'expérience consiste à observer l'évolution du niveau de signal reçu lorsque la distance entre l'antenne et le terminal mobile varie.

Les mesures sont réalisées en conservant autant que possible les mêmes conditions expérimentales.

### 7.3 Influence des obstacles

Plusieurs environnements peuvent être comparés :

- Espace dégagé.
- Environnement intérieur.
- Présence d'un mur.
- Présence d'une porte ou d'autres obstacles.

L'objectif est d'évaluer l'effet des obstacles sur la propagation radio.

### 7.4 Étude du Path Loss

Le Path Loss représente l'affaiblissement subi par le signal pendant sa propagation.

Le bilan radio général s'écrit :

```text
Path Loss = P_TX + G_TX + G_RX - P_RX - L
```

Où :

- `P_TX` : puissance d'émission.
- `P_RX` : puissance reçue.
- `G_TX` : gain de l'antenne d'émission.
- `G_RX` : gain de l'antenne de réception.
- `L` : pertes diverses du système.

Les unités utilisées sont les dBm pour les puissances et les dB pour les gains et pertes.

### 7.5 Modèles théoriques de propagation

Les résultats expérimentaux peuvent être confrontés à plusieurs modèles.

**Modèle FSPL — Free Space Path Loss**

Il représente l'affaiblissement théorique en espace libre :

```text
FSPL(dB) = 32.44 + 20 log10(f_MHz)
                     + 20 log10(d_km)
```

**Modèle Okumura-Hata**

Ce modèle permet d'estimer les pertes de propagation dans des environnements urbains, suburbains et ruraux, sous réserve de respecter son domaine de validité.

**Modèle Log-Distance**

```text
PL(d) = PL(d0) + 10 n log10(d/d0)
```

Ce modèle permet d'estimer l'exposant de propagation `n` à partir des mesures expérimentales.

### 7.6 Analyse et visualisation

Les données collectées peuvent être traitées avec Python afin de produire :

- Courbe RXLEV en fonction de la distance.
- Courbe Path Loss en fonction de la distance.
- Comparaison Path Loss expérimental et théorique.
- Évolution de RXQUAL et FER.
- Comparaison des environnements de propagation.
- Analyse statistique des mesures.

Les résultats doivent être accompagnés des conditions de mesure, des incertitudes et des limites des indicateurs disponibles.

## 🧰 8. Outils et scripts d'analyse

Les outils utilisés ou prévus pour le traitement expérimental comprennent :

| Outil | Utilisation |
|---|---|
| Python | Collecte et traitement des mesures |
| Pandas | Organisation et analyse des données |
| NumPy | Calculs numériques |
| Matplotlib | Tracé des graphiques |
| SQLite | Consultation des bases de données |
| UHD | Diagnostic de la SDR |
| tcpdump | Analyse du trafic réseau |
| Linux Terminal | Configuration et diagnostic |

Scripts développés ou utilisés dans le cadre du projet :

- `collecte_mesures.py` : collecte des données expérimentales.
- `ecoute_api.py` : écoute et récupération de données.
- `parse_chans.py` : traitement des informations de canaux radio.

## ⚠️ 9. Difficultés techniques rencontrées

| Difficulté | Approche de résolution |
|---|---|
| Reconnaissance de l'USRP B210 | Vérification UHD et accès USB |
| Accès USB depuis Docker | Transmission du périphérique USB au conteneur |
| Manque d'espace disque | Extension du stockage de la VM et gestion du stockage Docker |
| Configuration SIP | Vérification des comptes et du routage Asterisk |
| Communication entre services | Vérification des processus et des ports |
| Compatibilité Python | Adaptation des appels de communication ZeroMQ |
| Collecte des mesures | Développement de scripts de traitement dédiés |

## 📁 10. Organisation du dépôt

```text
OpenBTS-GSM-SDR-USRP-B210/
│
├── README.md
│
├── docs/
│   ├── rapport_projet.pdf
│   └── documentation_technique.pdf
│
├── configuration/
│   ├── config_openbts.xlsx
│   ├── sip.conf.example
│   └── extensions.conf.example
│
├── scripts/
│   ├── collecte_mesures.py
│   ├── ecoute_api.py
│   └── parse_chans.py
│
├── mesures/
│   ├── mesures_radio.xlsx
│   ├── mesures_sms.xlsx
│   └── modeles_propagation.xlsx
│
├── analyses/
│   ├── path_loss/
│   └── graphiques/
│
└── media/
    ├── images/
    └── demonstrations/
```

Cette structure est indicative et doit correspondre aux fichiers réellement présents dans le dépôt.

## 🔒 11. Sécurité et cadre réglementaire

Ce projet est exclusivement destiné à l'apprentissage, à la recherche et aux expérimentations académiques.

Toute émission radio doit être réalisée dans un environnement autorisé et maîtrisé, avec les autorisations réglementaires nécessaires.

La bande GSM 900 MHz étant utilisée par les opérateurs mobiles, les essais doivent être conduits sans provoquer d'interférences avec les réseaux commerciaux. Une enceinte blindée ou une liaison conduite avec atténuation adaptée peut être utilisée selon les conditions du laboratoire.

Les identifiants des abonnés, IMSI, clés SIM, mots de passe et informations personnelles ne doivent pas être publiés dans ce dépôt.

Les fichiers de configuration partagés doivent être expurgés de toute information sensible.

## 📚 12. Documentation et références

- [OpenBTS — Projet GitHub PentHertz](https://github.com/PentHertz/OpenBTS)
- [Ettus Research — USRP B210](https://www.ettus.com/all-products/ub210-kit/)
- [UHD — Documentation officielle](https://files.ettus.com/manual/)
- [Asterisk — Documentation](https://docs.asterisk.org/)
- [Docker — Documentation](https://docs.docker.com/)

Le rapport technique du projet présente l'architecture, le déploiement, les configurations, les tests et l'analyse expérimentale.

## 👨‍💻 13. Équipe du projet

**Projet réalisé par :**

- Omar Hassan Abdoul-Fatah
- YAMEOGO Ariel Barthélémy W.
- Nachda Nourouddine
- Souheib Hassan Ahmed

**Encadrant :** Pr. Mohamed Charif

**Établissement :** École Nationale des Sciences Appliquées de Tétouan (ENSA Tétouan)  
**Université :** Université Abdelmalek Essaâdi  
**Filière :** Génie des Systèmes des Télécommunications et Réseaux  
**Année universitaire :** 2026–2027  
**Lieu :** Tétouan, Maroc

## 🙏 14. Remerciements

Nous remercions notre encadrant, Pr. Mohamed Charif, pour son accompagnement et ses conseils tout au long de ce projet.

Nous remercions également l'ENSA Tétouan pour les moyens matériels et logiciels mis à notre disposition pour la réalisation de cette expérimentation.

## 📜 15. Licence et logiciels tiers

Ce dépôt rassemble des travaux académiques, des scripts, des configurations et des documents réalisés dans le cadre du projet.

OpenBTS, Asterisk, UHD, Docker et les autres composants tiers restent soumis à leurs licences respectives. Leur utilisation et leur redistribution doivent respecter les conditions de ces licences.

---

**OpenBTS-GSM-SDR-USRP-B210**  
*Déploiement d'un réseau GSM expérimental et étude des performances radio.*  
ENSA Tétouan — 2026–2027
