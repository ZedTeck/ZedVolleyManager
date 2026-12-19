# ZedVolleyManager v1.0

## À quoi sert ZedVolleyManager ? (Guide pour les arbitres FFVB)

**ZedVolleyManager** est votre assistant d'arbitrage et de table de marque pour le volley-ball 6×6 (règles FFVB / FIVB), conçu pour être utilisé **sans aucune connaissance informatique**.

Sur la chaise ou à la table de marque, l'application vous aide concrètement à :
- **Éviter toute erreur de rotation ou de service** : à chaque point marqué, les 6 joueurs de chaque équipe tournent automatiquement au bon endroit et le serveur actif est mis en évidence.
- **Suivre les libéros sans stress** : dès qu'un libéro passe en zone avant (P4), une alerte visuelle vous prévient immédiatement qu'il doit sortir et vous rappelle le numéro du joueur qu'il avait remplacé.
- **Ne plus perdre le fil du match** : suivi automatique des scores, des sets, du capitaine sur le terrain, du nombre de changements restants (6 par set), du chronomètre officiel de **30 secondes** pour les temps morts, ainsi que des cartons et sanctions.
- **Corriger une erreur en un clic** : un bouton **Annuler** permet de revenir en arrière à tout moment sur n'importe quelle action.
- **Arbitrer à plusieurs sur des écrans synchronisés** : le premier arbitre, le second arbitre et la table de marque peuvent relier leurs téléphones ou tablettes simplement en scannant un **QR code**. Tout ce que saisit l'arbitre principal s'affiche en direct chez les autres, et **plusieurs matchs peuvent se dérouler en parallèle dans le même gymnase sans jamais se gêner**.
- **Conserver une trace propre du match** : vous pouvez imprimer ou enregistrer en PDF la feuille de match complète (chronologie point par point et sanctions) à la fin de la rencontre.

### Pourquoi c'est simple à utiliser ?
- **Rien à installer** : il suffit d'ouvrir un simple lien Internet sur votre téléphone, votre tablette ou votre ordinateur.
- **Aucun compte, aucun mot de passe, aucune publicité** : vos données restent uniquement sur votre appareil.
- **Lisibilité pensée pour le gymnase** : gros chiffres lisibles de loin, thème sombre haute lisibilité (OLED) ou thème clair pour les gymnases très lumineux.

---

## Détails techniques et fonctionnalités principales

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
  - Mode **Maître / Esclaves** avec approbation manuelle obligatoire à la première connexion, cookie / jeton secret 128 bits pour la reconnexion automatique silencieuse, reprise de main (`Prendre la main`) et option **verrouillage de session (`🔒`)**.
  - Contrôle d'intégrité par empreinte avant tout échange.
  - **Plusieurs matchs en parallèle sans interférence** : chaque table de marque / match génère son propre identifiant de session aléatoire (`volley-xxxxxx`), son propre canal WebRTC chiffré P2P et ses propres jetons d'approbation isolés. Plusieurs terrains peuvent donc être arbitrés simultanément dans le même gymnase (ou sur différents tournois) sans jamais se perturber.
- **Historique & exports** : chronologie point par point, tableau des sanctions, archivage `localStorage`, export JSON et impression / PDF.

## Utilisation rapide

- **En local** : ouvrez directement [index.html](index.html) dans votre navigateur.
- **Pour la caméra (scan QR sur mobile)** : déployez `index.html` sur un hébergement HTTPS statique (GitHub Pages, Netlify, Vercel).

## Sécurité

Consultez le rapport compagnon [security-report.html](security-report.html) pour l'analyse de cybersécurité, le modèle de menaces et l'empreinte SHA-256 officielle de la version courante.

## Licence

Ce projet est distribué sous licence **GNU GPLv3** (copyleft fort : toute redistribution ou extension modifiée doit également être publiée sous licence GPLv3 avec son code source). Voir [LICENSE](LICENSE).
