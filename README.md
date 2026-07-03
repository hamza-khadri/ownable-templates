# ownable-templates

Registre de templates communautaires pour [Ownable](https://github.com/hamza-khadri/Ownable),
utilisé quand un utilisateur active "Autoriser la recherche de templates en
ligne" dans l'app.

## Format

- `index.json` à la racine : liste `{id, name, description, triggers, manifestUrl, previewUrl}`.
- `templates/<id>/manifest.json` : même schéma que les templates locaux
  d'Ownable (`id`, `name`, `description`, `triggers`, `variationPoints`).
- `templates/<id>/preview.html` : fichier HTML autonome avec des placeholders
  `{{ID}}` correspondant aux `variationPoints` du manifest.

## Ajouter un template

1. Créer `templates/<id>/manifest.json` et `templates/<id>/preview.html`.
2. Ajouter une entrée dans `index.json` pointant vers les URLs raw GitHub des
   deux fichiers.
3. Ouvrir une pull request.
