# Drone Video Streaming

Prototype de transmission vidéo en direct d'un drone DJI Mavic 4 Pro vers un navigateur Web, à l'aide de RTMP, FFmpeg, MediaMTX et WebRTC.

## Présentation

Ce projet vise à recevoir le flux vidéo transmis par la radiocommande DJI RC 2 Pro, à le traiter avec FFmpeg et à le rendre accessible dans un navigateur Web via MediaMTX et WebRTC.

Les essais documentés ont été réalisés sur un réseau Wi-Fi local.

## Architecture

```text
DJI Mavic 4 Pro
       |
       v
Radiocommande DJI RC 2 Pro
       |
       | RTMP
       v
PC Windows 11
       |
       v
MediaMTX - réception RTMP
       |
       v
FFmpeg - réencodage vidéo H.264
       |
       | RTMP
       v
MediaMTX - publication du flux
       |
       | WebRTC
       v
Lecteur Web HTML / CSS / JavaScript
       |
       v
Navigateur Web
```

## Technologies utilisées

- **MediaMTX** : réception et distribution du flux vidéo.
- **FFmpeg** : traitement et réencodage vidéo pour la compatibilité WebRTC.
- **WebRTC** : lecture du flux dans le navigateur.
- **HTML, CSS et JavaScript** : interface du lecteur vidéo.
- **Docker** : déploiement de la première solution testée avec Restreamer.
- **Restreamer** : première approche étudiée pour recevoir et diffuser le flux.

## Fichiers du dépôt

| Fichier | Description |
|---|---|
| `README.md` | Présentation et guide de démarrage |
| `lecteur_webrtc.html` | Interface Web du lecteur vidéo |
| `mediamtx.yml` | Configuration de MediaMTX |
| `RAPPORT_TECHNIQUE_STREAMING_DRONE.md` | Rapport détaillé des expérimentations |

## Prérequis

- Un PC Windows compatible avec les outils utilisés.
- FFmpeg installé et accessible depuis le terminal.
- MediaMTX pour Windows.
- Une radiocommande configurée pour transmettre un flux RTMP.
- Un navigateur Web compatible WebRTC.

## Démarrage

### 1. Lancer MediaMTX

Ouvrir PowerShell dans le dossier contenant MediaMTX et exécuter :

```powershell
.\mediamtx.exe
```

Vérifier que le serveur démarre correctement et que les ports nécessaires sont disponibles.

### 2. Configurer la source RTMP

Configurer la radiocommande pour envoyer le flux RTMP vers l'adresse IP du PC sur le réseau local.

Le chemin RTMP utilisé pendant les essais était :

```text
rtmp://<IP_DU_PC>:1935/live
```

Clé du flux :

```text
drone
```

L'adresse IP doit être remplacée par celle du PC sur le réseau utilisé.

### 3. Traiter le flux avec FFmpeg

Exemple de commande utilisée pendant les essais :

```powershell
ffmpeg -i rtmp://127.0.0.1:1935/live/drone -an -c:v libx264 -preset veryfast -tune zerolatency -pix_fmt yuv420p -bf 0 -g 30 -f flv rtmp://127.0.0.1:1935/live/webcam
```

Cette commande reçoit le flux RTMP `live/drone`, désactive l'audio, réencode la vidéo en H.264 sans B-frames, puis publie le résultat sur `live/webcam`.

### 4. Ouvrir le lecteur WebRTC

Ouvrir `lecteur_webrtc.html` dans un navigateur et vérifier que l'URL du lecteur correspond au chemin publié dans MediaMTX.

La configuration du lecteur doit correspondre à l'adresse IP du serveur et au chemin de flux réellement disponibles.

## Résultats des essais

- Réception du flux RTMP de la radiocommande sur le réseau local.
- Traitement du flux avec FFmpeg.
- Lecture du flux WebRTC dans un navigateur.
- Validation de la lecture depuis un deuxième ordinateur connecté au même réseau local.
- Durée d'un essai en conditions réelles : environ 10 minutes.
- Latence visuelle estimée : environ 5 secondes.

Ces résultats correspondent aux essais locaux documentés. L'accès depuis Internet, le déploiement sur un VPS, le nom de domaine, le HTTPS et l'authentification restent à mettre en place et à valider.

## Documentation technique

Consulter [`RAPPORT_TECHNIQUE_STREAMING_DRONE.md`](./RAPPORT_TECHNIQUE_STREAMING_DRONE.md) pour retrouver les étapes détaillées, les commandes utilisées, les difficultés rencontrées et les perspectives d'amélioration.

## Perspectives

- Déployer MediaMTX sur un VPS accessible depuis Internet.
- Configurer le pare-feu et les ports nécessaires.
- Mettre en place HTTPS et sécuriser l'accès au flux.
- Intégrer le lecteur dans une application Web.
- Tester plusieurs spectateurs simultanés.
- Mesurer précisément la latence, la résolution, le débit et la fréquence d'images.

## Auteur

Stagiaires

## Statut

Prototype fonctionnel sur réseau local. Le déploiement public et la sécurisation de l'accès restent à réaliser.
