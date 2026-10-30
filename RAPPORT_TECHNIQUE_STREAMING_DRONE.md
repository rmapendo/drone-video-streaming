# Mise en place d’une solution de transmission vidéo du drone vers une application web

| | |
|---|---|
| **Système étudié** | DJI Mavic 4 Pro, radiocommande DJI RC 2 Pro |
| **Environnement** | Ordinateur Windows 11 Pro |
| **Auteur** | Stagiaires drone |
| **Destinataire** | Superviseur |
| **Date du rapport** | 29 octobre 2026 |
| **Période des travaux** | Mi-septembre 2026 (début des essais Restreamer) jusqu’à fin octobre 2026. Dates exactes de chaque essai : information non documentée |

> **Convention.** Les paramètres (versions, ports, URL, adresses) correspondent à la configuration **testée** et ne sont pas universels. Les essais réalisés (sections 4 à 8) sont séparés des recommandations (section 12). Toute information absente des sources est signalée « **Information non documentée** ».

---

## 1. Résumé exécutif

- **Besoin :** afficher dans un navigateur web, avec une latence aussi faible que possible, la vidéo reçue par la radiocommande DJI RC 2 Pro, puis rendre ce flux accessible depuis Internet.
- **Solution 1 (Restreamer + Docker), mi-septembre 2026 :** le flux entrant était bien reçu et lu dans l’interface Restreamer, mais l’URL de lecture testée pour le navigateur ne fonctionnait pas (erreur de connexion). Une autre architecture a été explorée.
- **Solution 2 (FFmpeg + MediaMTX 1.21.1 sous Windows, sans Docker) :** MediaMTX reçoit le flux en RTMP et le diffuse en WebRTC. Les journaux ont révélé l’erreur `WebRTC doesn't support H264 streams with B-frames`, corrigée par un réencodage FFmpeg avec `-bf 0`.
- **Résultat :** la chaîne a été validée avec OBS, puis avec le **drone réel** (au sol puis en vol, environ 10 minutes de transmission fonctionnelle). Le flux a aussi été lu depuis **un second ordinateur du même réseau local**. Image jugée fluide ; latence globale observée d’environ **5 secondes**.
- **Non réalisé à ce jour :** test depuis un réseau extérieur, hébergement sur VPS, HTTPS, authentification, tests de charge. L’accès depuis Internet **n’est pas confirmé**.

---

## 2. Objectifs et exigences

- Rendre le flux du drone consultable dans un navigateur : la radiocommande n’affiche l’image qu’au pilote.
- Compatibilité avec un navigateur WebRTC, faible latence, stabilité, qualité vidéo acceptable.
- Architecture évolutive vers un accès via Internet.

| Objectif | Statut |
|---|---|
| Recevoir le flux du drone sur un PC Windows | Atteint |
| Lire le flux en WebRTC dans un navigateur (PC local) | Atteint |
| Lire le flux depuis un autre ordinateur du réseau local | Atteint |
| Validation avec le drone réel, au sol puis en vol (~10 min) | Atteint |
| Image fluide | Constat visuel, sans mesure instrumentée |
| Faible latence | Environ 5 s observées (chronométrage global) : à améliorer si l’exigence est plus stricte |
| Mesure de résolution, débit, images par seconde | Non réalisée |
| Accès depuis Internet / VPS / HTTPS / authentification | Non réalisé |

> Un test en réseau local ne garantit pas le fonctionnement via Internet : il n’inclut ni NAT, ni pare-feu extérieur, ni HTTPS, ni accès contrôlé.

---

## 3. Environnement technique et notions clés

### 3.1. Matériel et logiciels

| Élément | Détail |
|---|---|
| PC | Windows 11 Pro, Intel Core 5 210H (2,20 GHz), 16 Go de RAM |
| Drone / radiocommande | DJI Mavic 4 Pro / DJI RC 2 Pro, application DJI Fly |
| Docker / Restreamer | Docker 29.7.2 ; image `datarhei/restreamer:latest` ; conteneur `restreamer` |
| MediaMTX | v1.21.1, sous Windows, sans Docker |
| FFmpeg | 9.0.2-full_build-www.gyan.dev (compilé avec GCC 16.2.0) |
| OBS Studio | 32.2.2 |
| Navigateurs | Google Chrome, Microsoft Edge, Mozilla Firefox (versions : information non documentée) |
| Réseau | Wi-Fi « VIRUNGA WIFI » ; IPv4 du PC lors du test drone : `192.168.150.196` |

### 3.2. Ports de la configuration testée (MediaMTX)

| Usage | Port | Protocole |
|---|---|---|
| RTMP (publication) | 1935 | TCP |
| HLS | 8888 | TCP |
| WebRTC (page et signalisation) | 8889 | TCP |
| WebRTC (échanges média) | 8189 | UDP |

`mediamtx.yml` n’a **pas été modifié** : ce sont les valeurs de la configuration livrée avec l’installation.

### 3.3. Différences entre les notions

| Notion | Nature | Rôle dans le projet |
|---|---|---|
| **RTMP** | Protocole de transport | Envoi du flux (OBS ou drone) vers le serveur. Non lisible nativement par un navigateur. |
| **H.264** | Codec vidéo | Format de la vidéo. Peut contenir des *B-frames* (images dépendant d’images futures) que MediaMTX n’accepte pas en WebRTC. |
| **FFmpeg** | Outil de traitement | Lit le flux, le réencode sans B-frames et le republie. |
| **MediaMTX** | Serveur de flux | Reçoit le RTMP et redistribue vers les clients (WebRTC, HLS). |
| **WebRTC** | Technologie de lecture temps réel | Lecture à faible latence dans le navigateur ; exige un H.264 sans B-frames. |

Structure d’une URL RTMP : `rtmp://<serveur>:<port>/<application>/<flux>`. Le port 1935 est le port RTMP par défaut ; il peut donc être omis dans l’adresse saisie dans DJI Fly.

---

## 4. Solution 1 : Restreamer avec Docker (essai réalisé, mi-septembre 2026)

### 4.1. Installation

```bash
docker run -d --restart=always --rm --name restreamer \
-v /opt/restreamer/config:/core/config \
-v /opt/restreamer/data:/core/data \
-p 8080:8080 -p 8181:8181 \
-p 1935:1935 -p 1936:1936 \
-p 6000:6000/udp \
datarhei/restreamer:latest
```

| Paramètre | Rôle |
|---|---|
| `-d` | Exécution en arrière-plan |
| `--restart=always` | Redémarrage automatique du conteneur |
| `--rm` | Suppression du conteneur à son arrêt |
| `--name restreamer` | Nom du conteneur |
| `-v …/config:/core/config`, `-v …/data:/core/data` | Volumes de configuration et de données |
| `-p 8080:8080`, `-p 8181:8181` | Ports TCP 8080 et 8181 publiés |
| `-p 1935:1935`, `-p 1936:1936` | Ports TCP 1935 et 1936 publiés (dont RTMP) |
| `-p 6000:6000/udp` | Port UDP 6000 publié |
| `datarhei/restreamer:latest` | Image utilisée |

Interface d’administration : `http://localhost:8080/ui`.

### 4.2. Déroulement
1. Le PC et la radiocommande sont connectés au même réseau Wi-Fi.
2. Dans DJI Fly, l’adresse RTMP saisie est de la forme `rtmp://<adresse_ipv4_du_PC>/live`, avec la clé de flux `drone`.
3. Le flux entrant arrive dans Restreamer et se lit dans son interface.
4. L’URL testée dans le navigateur, `http://localhost:6000`, ne permet pas d’afficher le flux : le problème est décrit comme une **erreur de connexion** (message exact non conservé).

### 4.3. Vérifications effectuées
Test dans plusieurs navigateurs, redémarrage de Docker, vérification du pare-feu Windows. Aucune n’a résolu le problème dans l’application web.

### 4.4. Analyse (hypothèse non confirmée)
Dans la commande, le port 6000 est publié en **UDP**, alors qu’une URL `http://` s’appuie sur TCP. Cette incohérence pourrait expliquer l’erreur de connexion, mais ce point n’a pas été vérifié.

**Portée :** ce constat concerne notre configuration et ne remet pas en cause Restreamer de manière générale. Il a conduit à explorer FFmpeg + MediaMTX.

---

## 5. Solution 2 : FFmpeg + MediaMTX sous Windows (essai réalisé)

**Principe :** séparer la réception et la diffusion (MediaMTX) du traitement vidéo (FFmpeg), afin de corriger le flux sans modifier la source ni le serveur.

### 5.1. Installation et lancement de MediaMTX
- Archive Windows téléchargée puis extraite dans `C:\Users\MAPENDO ROMEO\mediamtx` (version v1.21.1).
- Lancement depuis PowerShell :

```powershell
cd mediamtx
.\mediamtx.exe
```

- Vérification de l’écoute du port RTMP (PowerShell, sortie : port 1935 en écoute sur l’adresse générique `::`) :

```powershell
Get-NetTCPConnection -LocalPort 1935 -State Listen
```

`127.0.0.1` ne désigne que le PC lui-même (utilisé par OBS et FFmpeg locaux). `192.168.150.196` est l’adresse du PC sur le Wi-Fi, utilisée par la radiocommande et les autres machines.

### 5.2. Tests avec OBS Studio
OBS a servi de source de test avec une **webcam**.

| Réglage OBS | Valeur |
|---|---|
| Service | Personnalisé |
| Serveur | `rtmp://127.0.0.1:1935/live` |
| Clé de stream | `source` |
| URL RTMP résultante | `rtmp://127.0.0.1:1935/live/source` |
| Lecture WebRTC testée | `http://127.0.0.1:8889/live/webcam` |

Le nom `webcam` désigne le chemin de sortie de FFmpeg dans MediaMTX ; il n’est pas le nom de la source OBS. Ces chemins sont propres à ce test.

---

## 6. Diagnostic de l’erreur WebRTC

**Journaux MediaMTX observés** (identifiants de session omis) :

```text
WAR [WebRTC] [session ...] skipping track 2 (MPEG-4 Audio)
INF [WebRTC] [session ...] peer connection established
INF [WebRTC] [session ...] is reading from path 'live/webcam', 1 track (H264)
INF [WebRTC] [session ...] closed: WebRTC doesn't support H264 streams with B-frames
```

**Analyse**
- La connexion WebRTC s’établit (négociation réseau indépendante du contenu), puis le serveur ferme la session car le flux H.264 contient des B-frames, qu’il ne relaie pas en WebRTC : la vidéo ne s’affiche donc pas.
- L’avertissement sur la piste audio MPEG-4 ignorée est un **problème distinct** : ce codec audio n’est pas relayé en WebRTC. Il n’est pas la cause de la fermeture.
- Le réglage des B-frames n’a pas été trouvé dans OBS. Les autres essais avant FFmpeg se limitaient à des essais de connexion et de lecture ; le détail est non documenté.

---

## 7. Correction avec FFmpeg

### 7.1. Commande validée (test OBS)

```powershell
ffmpeg -i rtmp://127.0.0.1:1935/live/source -an -c:v libx264 -preset veryfast -tune zerolatency -pix_fmt yuv420p -bf 0 -g 30 -f flv rtmp://127.0.0.1:1935/live/webcam
```

| Paramètre | Rôle |
|---|---|
| `-i rtmp://127.0.0.1:1935/live/source` | Flux d’entrée, lu sur MediaMTX |
| `-an` | Supprime l’audio (évite la piste MPEG-4 non supportée) |
| `-c:v libx264` | Réencode la vidéo en H.264 |
| `-preset veryfast` | Compromis entre charge de calcul et vitesse d’encodage |
| `-tune zerolatency` | Réglages visant à réduire la latence |
| `-pix_fmt yuv420p` | Format de pixels largement compatible |
| `-bf 0` | **Aucune B-frame** : cœur de la correction |
| `-g 30` | Une image clé toutes les 30 images |
| `-f flv` | Conteneur requis pour la sortie RTMP |
| `rtmp://127.0.0.1:1935/live/webcam` | Republication vers MediaMTX |

`live/source` reçoit le flux brut et `live/webcam` le flux corrigé : le navigateur lit uniquement `live/webcam`.

### 7.2. Erreur initiale

```text
Error opening input file rtmp://127.0.0.1:1935/live/source
```

Cause confirmée : le streaming OBS n’était pas encore démarré, donc la source n’existait pas. Après son démarrage, FFmpeg a fonctionné. Ce n’est pas une défaillance de FFmpeg.

### 7.3. Conditions de fonctionnement
MediaMTX démarré, source publiée, FFmpeg lancé **après** la source et maintenu en exécution, navigateur sur le chemin de sortie.

---

## 8. Validation avec le drone réel

| Élément | Test OBS | Test drone |
|---|---|---|
| Serveur saisi dans la source | `rtmp://127.0.0.1:1935/live` (OBS) | `rtmp://<IP_DU_PC>:1935/live` (DJI Fly) |
| Clé de flux | `source` | `drone` |
| Entrée FFmpeg | `live/source` | `live/drone` |
| Sortie FFmpeg | `live/webcam` | `live/webcam` |

Commande utilisée avec le drone (seule l’entrée change) :

```powershell
ffmpeg -i rtmp://127.0.0.1:1935/live/drone -an -c:v libx264 -preset veryfast -tune zerolatency -pix_fmt yuv420p -bf 0 -g 30 -f flv rtmp://127.0.0.1:1935/live/webcam
```

La sortie reste `live/webcam`, pour que le navigateur lise la même adresse WebRTC que lors du test OBS.

**Conditions du test**
- Radiocommande et PC sur le réseau « VIRUNGA WIFI » ; PC en `192.168.150.196`.
- Drone d’abord au sol, puis en vol ; transmission fonctionnelle pendant environ 10 minutes.
- Lecture vérifiée sur le PC (`http://127.0.0.1:8889/live/webcam`) et depuis un autre ordinateur du réseau local (URL exacte : `http://192.168.150.196:8889/live/webcam`).
- Un petit lecteur HTML/CSS/JavaScript a été développé pour tester la lecture WebRTC.

**Résultats observés**
- Image jugée fluide.
- Latence d’environ 5 secondes entre la radiocommande et le navigateur, estimée par chronométrage du délai global. Elle englobe toute la chaîne (liaison radio, Wi-Fi, RTMP, réencodage FFmpeg, WebRTC) et n’isole pas la part de chaque composant.
- Aucune mesure instrumentée de résolution, de débit ou d’images par seconde.

**Portée :** validation fonctionnelle en réseau local. Aucun test depuis un réseau extérieur, aucun VPS, aucun nom de domaine à ce jour.

---

## 9. Architecture validée

```mermaid
flowchart LR
    OBS["OBS Studio (test)<br/>webcam"] -->|"RTMP :1935<br/>live/source"| MTX
    DRONE["Mavic 4 Pro"] -->|liaison radio| RC["DJI RC 2 Pro<br/>(DJI Fly)"]
    RC -->|"RTMP via Wi-Fi<br/>rtmp://192.168.150.196/live/drone"| MTX

    subgraph PC["PC Windows 11 (192.168.150.196)"]
        MTX["MediaMTX 1.21.1"]
        FF["FFmpeg<br/>H.264 sans B-frames, sans audio"]
        MTX -->|"RTMP lecture<br/>live/source (OBS) ou live/drone"| FF
        FF -->|"RTMP publication<br/>live/webcam"| MTX
    end

    MTX -->|"WebRTC :8889 TCP / :8189 UDP<br/>live/webcam"| NAV1["Navigateur du PC<br/>127.0.0.1:8889"]
    MTX -->|"WebRTC, réseau local"| NAV2["Navigateur d’un autre ordinateur<br/>du même réseau"]
```

Le schéma ne contient que des composants réellement utilisés. Restreamer (abandonné), le VPS, HTTPS et TURN n’y figurent pas.

---

## 10. Procédure de reproduction

Fenêtres à garder ouvertes pendant le streaming : MediaMTX, source (OBS ou DJI Fly), FFmpeg, navigateur.

| # | Étape | Où | Action / commande | Vérification |
|---|---|---|---|---|
| 1 | Démarrer MediaMTX | PowerShell n°1 | `cd mediamtx` puis `.\mediamtx.exe` | Journal sans erreur de démarrage |
| 2 | Vérifier le port RTMP | PowerShell n°2 | `Get-NetTCPConnection -LocalPort 1935 -State Listen` | Port 1935 en écoute |
| 3a | Source test | OBS : service Personnalisé, serveur `rtmp://127.0.0.1:1935/live`, clé `source`, puis **Démarrer le streaming** | — | Flux reçu par MediaMTX |
| 3b | Source drone | DJI Fly : serveur `rtmp://<IP_DU_PC>/live`, clé `drone` | IP du PC obtenue avec `ipconfig` | Flux reçu par MediaMTX |
| 4 | Lancer FFmpeg | PowerShell n°2 | Commande du § 7.1 (OBS) ou § 8 (drone) | Pas d’erreur `Error opening input file` ; FFmpeg tourne en continu |
| 5 | Lire la vidéo | Navigateur | `http://127.0.0.1:8889/live/webcam` (sur le PC) | Image affichée, pas de fermeture B-frames dans les journaux |

**Ordre impératif :** MediaMTX, puis source, puis FFmpeg, puis navigateur.

**Points d’attention**
- Le conteneur Restreamer publie aussi le port 1935 : il ne doit pas être actif en même temps que MediaMTX (conflit de port possible, non constaté dans nos essais).
- Règles du pare-feu Windows pour la radiocommande et les autres machines : information non documentée.

**Checklist finale :** ☐ MediaMTX actif ☐ source publiée ☐ FFmpeg actif ☐ vidéo affichée ☐ pas d’erreur B-frames.

---

## 11. Dépannage

| Problème | Cause | Diagnostic | Solution | Résultat |
|---|---|---|---|---|
| `Error opening input file …/live/source` | **Confirmée** : streaming OBS non démarré | Message FFmpeg, état d’OBS | Démarrer OBS puis FFmpeg | FFmpeg fonctionne |
| `WebRTC doesn't support H264 streams with B-frames` | **Confirmée** : flux H.264 avec B-frames | Journaux MediaMTX | Réencodage FFmpeg `-bf 0` | Chaîne fonctionnelle |
| `skipping track 2 (MPEG-4 Audio)` | Codec audio non relayé en WebRTC (problème distinct) | Journaux MediaMTX | `-an` | Flux sans audio |
| Erreur de connexion sur `http://localhost:6000` (Restreamer) | **Hypothèse** : port 6000 publié en UDP alors qu’une URL HTTP utilise TCP | Test dans plusieurs navigateurs, redémarrage de Docker, pare-feu | Non résolu ; changement d’architecture | Lecture fonctionnelle avec la solution 2 |

---

## 12. Limites et perspectives

### 12.1. Limites constatées
- Validation en réseau local uniquement.
- Latence d’environ 5 s, non décomposée.
- Audio désactivé ; réencodage consommateur de CPU.
- Aucune mesure instrumentée de la qualité vidéo ; authentification absente.

### 12.2. Recommandations (non réalisées)

| Sujet | Piste |
|---|---|
| VPS et accès Internet | Déployer MediaMTX (et FFmpeg) sur un serveur à IP publique, puis tester depuis un réseau extérieur |
| Pare-feu | N’ouvrir que les ports nécessaires (dont UDP 8189 pour WebRTC) |
| NAT | Configurer WebRTC derrière un NAT (adresse publique annoncée, STUN/TURN si besoin) |
| Domaine et HTTPS | Nom de domaine et certificat TLS |
| Sécurisation | Authentification et gestion des accès pour la publication et la lecture |
| Exploitation | Redémarrage automatique, supervision, reconnexion si la source disparaît |
| Performance | Mesurer la latence par composant ; ajuster `-preset`, débit et `-g` ; tests de charge |
| Intégration | Intégrer le lecteur WebRTC dans l’application web finale (technologie et nombre de spectateurs : non définis) |

---

## 13. Conclusion

Deux approches ont été explorées. Restreamer recevait le flux mais ne permettait pas la lecture attendue dans le navigateur dans notre configuration. L’architecture FFmpeg + MediaMTX a permis d’identifier et corriger la cause du blocage WebRTC (B-frames par réencodage `-bf 0`) et a été validée avec OBS puis avec le drone réel, au sol et en vol, avec lecture depuis un second ordinateur du réseau local. Les prochaines étapes sont le déploiement sur VPS, la sécurisation (HTTPS, authentification, pare-feu, NAT), la mesure et la réduction de la latence, puis l’intégration dans l’application web.

---

## Annexes

**A. Commandes utilisées :** `docker run …` (§ 4.1) ; `cd mediamtx` et `.\mediamtx.exe` (§ 5.1) ; `Get-NetTCPConnection -LocalPort 1935 -State Listen` (§ 5.1) ; `ffmpeg …` (§ 7.1 et § 8).

**B. URL :** `rtmp://127.0.0.1:1935/live/source`, `rtmp://127.0.0.1:1935/live/drone`, `rtmp://127.0.0.1:1935/live/webcam`, `rtmp://<IP_DU_PC>/live` (DJI Fly), `http://127.0.0.1:8889/live/webcam`, `http://localhost:8080/ui` (Restreamer).

**C. Fichiers de configuration :** `mediamtx.yml` non modifié (valeurs par défaut de l’installation).


