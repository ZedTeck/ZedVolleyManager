# ZedVolleyManager v1.0

Application web autonome (un seul fichier `index.html`, sans build ni serveur backend) dédiée à l'arbitrage de volley-ball 6x6 (règles FIVB / FFVB) sur mobile, tablette et Mac.

## Fonctionnalités principales

- **Parcours en 4 étapes** : `Effectifs` → `Avant set` → `Terrain` → `Historique`.
- **Effectifs** : saisie simple en listes (numéro obligatoire, nom optionnel), désignation du capitaine (`C`), jusqu'à 2 libéros, validation d'unicité des numéros sur toute l'équipe (libéros inclus), import/export par équipe au format **`.zteam` (V1)**.
- **Avant set** : composition rapide du 6 de départ face au filet avec auto-avance `P1 → P6`, exclusion automatique des blessés définitifs / disqualifiés, reprise du 6 précédent, inversion des côtés et changement du premier serveur. (Onglet verrouillé pendant le set en cours, réouvert automatiquement à chaque fin de set.)
- **Terrain en direct** :
  - Rendu tactique **OLED High-Contrast** (noir pur, cyan/orange, filet avec antennes) et **Arena Minimal Clair**, police géométrique `Chakra Petch`.
  - Scoreboard, rotations automatiques au changement de service, changements max avec exception blessure hors quota, libéro avec alerte de sortie en zone avant (`P4`).
  - **Chrono temps mort** (30s officiel, configurable) annulable avec restitution du TM.
  - **Capitaine sur le terrain (`CG`)** demandé automatiquement si le capitaine d'équipe est absent/remplacé.
  - **Sanctions FIVB/FFVB** : carton jaune, carton rouge (+1 pt & service adverse), exclusion temporaire (fin de set), exclusion définitive (disqualification).
  - **Équipe incomplète** : retrait immédiat du joueur, choix entre **Forfait de set** (prioritaire officiel) ou **mode amical 5 joueurs** (3 avant / 2 arrière).
  - **Blessure définitive** et **Forfait de set** manuel.
  - **Undo / Redo illimité** (`Cmd/Ctrl+Z`, `Cmd/Ctrl+Y`).
- **Synchronisation multi-arbitres par QR code (WebRTC / PeerJS)** :
  - Mode **Maître / Esclaves** avec reprise de main (`Prendre la main`).
  - Contrôle d'intégrité par empreinte **SHA-256** avant tout échange.
- **Historique & exports** : chronologie point par point, tableau des sanctions, archivage `localStorage`, export JSON et impression / PDF.

## Utilisation rapide

- **En local** : ouvrez directement [index.html](index.html) dans votre navigateur.
- **Pour la caméra (scan QR sur mobile)** : déployez `index.html` sur un hébergement HTTPS statique (GitHub Pages, Netlify, Vercel).

## Sécurité

Consultez le rapport compagnon [security-report.html](security-report.html) pour l'analyse de cybersécurité, le modèle de menaces et l'empreinte SHA-256 officielle de la version courante.

## Licence

Ce projet est distribué sous licence **GNU GPLv3** (copyleft fort : toute redistribution ou extension modifiée doit également être publiée sous licence GPLv3 avec son code source). Voir [LICENSE](LICENSE).
