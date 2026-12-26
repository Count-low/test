# Dofus Ultimate — Companion Web

Version 0.3.0 — application web statique pour GitHub Pages.

## Publication
Le dépôt est configuré pour GitHub Pages via GitHub Actions. Dans **Settings → Pages**, sélectionner **GitHub Actions** comme source de déploiement. Chaque push sur `main` publiera automatiquement `index.html`.

## Utilisation
Ouvrir l'URL GitHub Pages dans Safari. Aucune installation locale n'est nécessaire.

## Données
Les données sont stockées dans le `localStorage` du navigateur sur l'appareil utilisé. Elles ne sont pas synchronisées. Utiliser l'export JSON pour sauvegarder ou transférer les données.

## Modules
- Vue générale et profil de personnage
- Suivi XP et historique de sessions (saisie manuelle)
- Préparation tactique et notes de combat
- Journal de récolte et suivi des métiers
- Inventaire de ressources
- Journal économique en kamas
- Paramètres et import/export JSON

Les seuils XP, données de monstres, recettes, cartes et prix ne sont pas préchargés. Les valeurs sont à saisir manuellement et ne sont pas présentées comme des données officielles.

Cette édition est un compagnon web de suivi et de planification. Elle ne se connecte pas au client Dofus et ne pilote pas les actions en jeu.
