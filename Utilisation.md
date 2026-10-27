# Utiliser Docker Tracer

## Importer le Compose

Déposez un fichier Compose dans la zone d’import ou utilisez **Importer un Compose**. Dans l’atelier navigateur, les fichiers référencés par `include`, `extends`, `.env` et `env_file` ne sont pas chargés automatiquement depuis votre disque.

## Explorer et modifier

Sélectionnez un équipement pour afficher ses réglages. Utilisez la carte pour explorer les services et les réseaux, puis la configuration YAML pour relire la déclaration complète. La palette permet d’ajouter des équipements et les outils de connexion de modifier leurs liens.

## Exporter

Exportez le Compose pour conserver le résultat. Dans le navigateur, fermer l’onglet supprime le travail resté uniquement en mémoire.

## Travailler sur Docker en local

L’application locale peut se connecter à Docker local ou à un hôte Linux distant par SSH. L’état des conteneurs, les journaux, les fichiers et le terminal demandent une connexion et les droits nécessaires.

La carte d’un fichier décrit sa configuration ; elle ne prouve pas à elle seule que les conteneurs tournent ni que leurs connexions fonctionnent. Examinez l’aperçu et les sauvegardes avant d’appliquer un changement.

## Avec AutoDocker

[AutoDocker](https://github.com/caroneloham/autodocker) aide à créer le Compose initial. Vous pouvez ensuite l’importer dans Docker Tracer pour l’explorer et le faire évoluer.

Docker Tracer est en bêta et encore en cours de finalisation. Le [périmètre de vérification](https://github.com/caroneloham/docker-tracer/blob/main/VERIFICATION.md) détaille les limites des contrôles réalisés.

En cas de problème, consultez le [guide de dépannage](https://github.com/caroneloham/docker-tracer/wiki/Depannage).
