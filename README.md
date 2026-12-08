# Nuzlocke LoL — mises à jour

Ce dépôt sert aux mises à jour automatiques de l'appli Windows « Nuzlocke LoL ».

- `index.html` : la page de l'appli (interface et règles).
- `version.json` : numéro de la dernière version. L'appli le lit au démarrage et toutes les 3 heures.

Quand `version.json` annonce une version plus récente, l'appli télécharge `index.html`
et propose de redémarrer. Les runs restent enregistrées sur chaque PC.
