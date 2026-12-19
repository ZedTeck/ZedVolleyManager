# Changelog

## [1.0] — 2026-12-19

### Ajouté
- Application autonome en un seul fichier HTML (`index.html`) compatible mobile, tablette et Mac.
- Parcours d'arbitrage en 4 étapes : `Effectifs`, `Avant set` (`P1 → P6` auto-avance), `Terrain` et `Historique`.
- Validation complète de la feuille de match (erreurs bloquantes et avertissements non bloquants) et unicité stricte des numéros (libéros inclus).
- Format d'échange par équipe `.zteam` (JSON `{ "zteam": { "version": "V1", "data": ... } }`).
- Synchronisation temps réel Maître/Esclaves par QR code (PeerJS/WebRTC) avec vérification d'empreinte **SHA-256**.
- Gestion du capitaine d'équipe (`C`) et du capitaine sur le terrain (`CG`).
- Gestion des libéros (jusqu'à 2 par équipe) avec alerte automatique de sortie en zone avant.
- Gestion des changements max avec exception blessure hors quota.
- Chronomètre de temps mort (30s configurable) avec bip discret et annulation.
- Sanctions disciplinaires FIVB/FFVB (jaune, rouge, exclusion temporaire et définitive), mode amical 5 joueurs (3 avant / 2 arrière), blessure définitive et forfait de set.
- Identité visuelle **ZedVolleyManager** (logo géométrique embarqué), thèmes **OLED High-Contrast** et **Arena Minimal Clair**, police `Chakra Petch`.
- Rapport de cybersécurité compagnon (`security-report.html`).
