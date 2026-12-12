## Hygiène disque (obligatoire)

- **Gestionnaire** : Gradle. Le cache est déjà mutualisé dans `~/.gradle`, ne pas le dupliquer dans le projet.
- **Nettoyage en fin de tâche** : une fois build/tests terminés, supprimer les artefacts régénérables : `build/`, `.gradle/` et `.kotlin/`. Ne jamais supprimer sources, `.env`, volumes Docker ni données.
- **Gradle** : après un build, nettoyer `build/`, `.gradle/` et `.kotlin/` (`./gradlew clean`).
- **Indexation WebStorm** : marquer les dossiers générés ci-dessus comme *Excluded* (Settings > Directories).
- **Nouveau fichier lourd** (captures, logs, sorties de tests) : l'ajouter à `.gitignore` et prévoir sa purge.
