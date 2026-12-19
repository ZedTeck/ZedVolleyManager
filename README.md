# ZedVolleyManager v1.0

## Arbitrer ensemble, simplement (Guide pour les arbitres FFVB)

**ZedVolleyManager** est une application web **collaborative** d'arbitrage et de table de marque pour le **volley-ball 6×6 (règles FFVB / FIVB)**, conçue pour être utilisée **sans aucune connaissance informatique**.

Son objectif principal est de permettre au **1er arbitre**, au **2e arbitre** et à la **table de marque** de **travailler ensemble en temps réel**, chacun sur son propre téléphone, sa tablette ou son ordinateur, **sans jamais perdre le fil du match**.

---

## Une application pensée pour la collaboration entre arbitres

- **Connexion instantanée par QR code** : un arbitre affiche son **QR code**, les autres le scannent et tous les écrans se **synchronisent immédiatement en direct** (effectifs, compositions avant set, scores, rotations, libéros, temps morts et sanctions).
- **Passage de relais fluide (« Prendre la main »)** : **un seul arbitre a la main** pour saisir les actions pendant que les autres suivent en **lecture seule** — mais n'importe quel arbitre connecté peut **prendre la main en un clic** sans jamais couper la connexion des autres écrans. Le **Maître (Hub)** relaie automatiquement chaque action à toute l'équipe arbitrale.
- **Reconnexion automatique et silencieuse** : si un téléphone se met en veille, perd le réseau ou rafraîchit la page, il se **reconnecte automatiquement** grâce à son **cookie de session sécurisé**, sans jamais interrompre le match.
- **Accès maîtrisé et sécurisé** : à la première connexion, le maître **valide manuellement** l'identité de chaque arbitre, et peut **verrouiller la session (`🔒`)** pour garantir qu'**aucun inconnu ne puisse rejoindre le match**.
- **Plusieurs matchs en parallèle dans le même gymnase** : chaque terrain dispose de sa **propre session isolée et chiffrée**. Vous pouvez arbitrer **plusieurs rencontres simultanément** lors d'un tournoi sans aucune interférence.
- **Partage facile des équipes (`.zteam`)** : préparez une fiche d'équipe une seule fois et **partagez-la entre arbitres** pour la réutiliser d'un match à l'autre.

> **💡 Conseil avisé pour le jour de match :** placez de préférence l'appareil **Maître (Hub)** sur la **table de marque** (tablette ou ordinateur fixe, idéalement branché sur secteur). C'est l'appareil le plus stable qui héberge la session : le **1er arbitre** et le **2e arbitre** s'y connectent en **Esclaves** et peuvent **prendre ou rendre la main** à tout moment sans jamais interrompre la synchronisation !

---

## Ce que ZedVolleyManager fait pour vous pendant le match

- **Zéro erreur de rotation ou de service** : à chaque point gagné, les **6 positions (`P1` à `P6`)** tournent automatiquement et le **serveur actif** est mis en évidence.
- **Suivi automatique des libéros** : dès qu'un **libéro** passe en zone avant (`P4`), une **alerte visuelle** vous prévient qu'il doit sortir et vous rappelle le numéro du joueur qu'il avait remplacé.
- **Suivi complet du règlement FFVB / FIVB** :
  - **Capitaine d'équipe (`C`)** et désignation rapide d'un **capitaine sur le terrain (`CG`)** s'il est absent ou remplacé.
  - **Quota des 6 changements par set** avec option **changement exceptionnel (blessure)**.
  - **Chronomètre officiel de 30 secondes** pour les **temps morts** (avec bip discret et bouton **Annuler**).
  - **Sanctions disciplinaires** (**carton jaune**, **carton rouge** avec +1 point et rotation adverse, **exclusion temporaire**, **disqualification**), **blessure définitive**, **forfait de set** et **mode amical 5 joueurs**.
- **Droit à l'erreur immédiat** : boutons **Annuler / Rétablir** illimités sur toutes les actions.
- **Feuille de match imprimable / PDF** : conservez l'**historique détaillé point par point** et le **tableau des sanctions**.

### Pourquoi tout le monde peut l'utiliser immédiatement ?
- **Rien à installer** : ouvrez simplement le lien web sur **mobile, tablette ou ordinateur** : https://zedteck.github.io/ZedVolleyManager/
- **Aucun compte, aucun mot de passe, aucune publicité** : vos données restent **exclusivement sur votre appareil**.
- **Lisibilité pensée pour le gymnase** : gros chiffres lisibles à distance, **thème sombre OLED haute lisibilité** ou **thème clair** pour les salles très lumineuses.
- **Écran maintenu allumé automatiquement (`🔆`)** : l'application utilise l'API **Screen Wake Lock** (en **HTTPS**) pour **empêcher le téléphone ou la tablette de se mettre en veille** pendant le match (désactivable d'un clic sur l'icône `🔆` / `💤` en haut à droite pour économiser la batterie). Couplé au **thème OLED noir pur**, la consommation reste minimale.

---

## Parcours en 4 étapes

1. **`Effectifs`** : saisie simple en **listes** (joueurs, **libéros**, **capitaine**), import/export **`.zteam` (V1)** par équipe et **vérification complète** avant de démarrer. *(Verrouillé en lecture seule dès le début du match.)*
2. **`Avant set`** : composition ultra-rapide du **6 de départ face au filet** avec **auto-avance `P1 → P6`**, exclusion automatique des **disqualifiés / blessés définitifs**, choix du **côté** et du **premier serveur**. *(Grisé pendant le set, réouvert automatiquement à chaque fin de set.)*
3. **`Terrain`** : **scoreboard en direct**, **rotations automatiques**, **remplacements**, **libéro**, **chrono temps mort**, **sanctions**, **blessure définitive**, **forfait de set** et **Annuler / Rétablir**.
4. **`Historique`** : résumé des sets, **tableau des sanctions**, **chronologie complète**, archivage local, **export JSON** et **impression / PDF**.

---

## Sécurité et transparence

Consultez le rapport compagnon [security-report.html](security-report.html) pour l'analyse de **cybersécurité** (chiffrement **WebRTC DTLS/SRTP**, approbation manuelle, **jeton de session 128 bits**, contrôle d'intégrité par **checksum** et respect **RGPD**).

## Projet libre et collaboratif (Licence GNU GPLv3)

**ZedVolleyManager** est distribué sous licence **GNU GPLv3** (**copyleft fort**) : tout club, comité ou développeur peut l'utiliser librement et l'améliorer, à condition de **partager ses améliorations avec la communauté** sous la même licence. Voir [LICENSE](LICENSE).
