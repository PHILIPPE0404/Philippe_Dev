# SiteBase

Portail statique qui liste automatiquement les fichiers HTML du dossier `sites/`.

## Installation

1. Crée un dépôt GitHub nommé `sitebase`.
2. Mets tout le contenu de ce dossier à la racine du dépôt.
3. Dans `index.html`, remplace `TON_PSEUDO_GITHUB` par ton pseudo GitHub.
4. Vérifie `GITHUB_REPO` et `GITHUB_BRANCH` si tu as choisi d'autres noms.
5. Le dépôt doit être public pour que l'API GitHub puisse lire la liste des fichiers.
6. Sur Render, crée un **Static Site** relié au dépôt :
   - Build Command : vide
   - Publish Directory : `.`
7. Déploie.

## Ajouter un client

Ajoute simplement un fichier HTML dans `sites/`.

Exemple : `sites/maxime-ragne-plomberie.html`

Il apparaîtra automatiquement dans le catalogue et son adresse sera :

`https://TON-SITE.onrender.com/maxime-ragne-plomberie`

Le nom affiché est généré à partir du nom du fichier : les tirets et underscores deviennent des espaces.

## Important

- Ne mets pas de `config.json`.
- Ne modifie pas `render.yaml` pour chaque nouveau client.
- Utilise des noms de fichiers simples, sans espaces ni accents, par exemple `salon-coiffure.html`.
- Le catalogue interroge l'API GitHub publique à l'ouverture. La mise à jour est donc visible dès que le fichier est présent sur GitHub et que le déploiement Render est terminé.
- Les règles de réécriture `/:slug` et `/:slug/` servent le fichier correspondant dans `sites/` sans changer l'adresse affichée dans le navigateur.
