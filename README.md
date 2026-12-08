# Boune Player

Lecteur MP3 rétro installable (application web) pour Android et iPhone : playlist gardée sur l'appareil, visualiseur, quatre skins, commandes sur l'écran verrouillé, fonctionne hors connexion.

## Mise en ligne (GitHub Pages)

1. Mettre tous les fichiers de ce dossier à la racine du dépôt.
2. Sur GitHub : Settings > Pages > Source « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. L'adresse sera : `https://<compte>.github.io/<dépôt>/`

## Installation

- **Android (Chrome)** : ouvrir l'adresse, menu ⋮ > « Installer l'application » (ou « Ajouter à l'écran d'accueil »).
- **iPhone (Safari)** : ouvrir l'adresse, bouton Partager > « Sur l'écran d'accueil ».

## Mise à jour

Après une modification de `index.html`, augmenter le numéro de `CACHE` dans `sw.js` (ex. `boune-player-v2`).

## Fichiers

- `index.html` : l'application
- `manifest.webmanifest` : nom, couleurs, icônes
- `sw.js` : fonctionnement hors connexion
- `icon-*.png` : icônes
