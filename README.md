# MyTrail Coach - PWA v1

Prototype personnel mobile, blanc et orange, sans données fictives.

## Utilisation

Héberger les fichiers ensemble sur un site **HTTPS** (GitHub Pages, Netlify ou autre hébergement statique). Ouvrir l'adresse dans Safari sur iPhone, puis **Partager > Sur l'écran d'accueil**.

Un double-clic local sur `index.html` permet de voir l'interface sur ordinateur, mais l'installation PWA et le service worker exigent HTTPS ou localhost.

## Fonctionnalités
- Tableau de bord et navigation mobile
- Création/suppression de séances planifiées
- Objectif sportif et disponibilités
- Notes pour le futur coach IA
- Statistiques des séances planifiées
- Stockage local dans le navigateur et export JSON
- Cache hors ligne des fichiers de l'application

## Non inclus dans cette version
- Connexion Strava OAuth et import d'activités
- Analyse et génération IA
- Transfert des séances à Suunto
- Lecture directe de l'inclinaison du tapis CARE 18

Ces fonctions nécessitent des API et, pour Strava/IA, un backend sécurisé. Ne jamais placer les secrets API dans `app.js`.

## Confidentialité
Les données saisies sont enregistrées dans `localStorage` sur l'appareil. Ce n'est pas un stockage chiffré ni une sauvegarde cloud. Utiliser l'export JSON pour les conserver.
