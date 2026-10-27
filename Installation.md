# Installer Docker Tracer

## Atelier navigateur

Ouvrez [l’atelier en ligne](https://autodocker.eu/essai/tracer/). Importez un Compose, modifiez sa carte et exportez le résultat. Les données restent en mémoire dans l’onglet ; exportez votre travail avant de le fermer. Ce mode ne contacte pas de moteur Docker et n’exécute aucune commande.

## Windows x64

1. Téléchargez l’archive Windows dans les [versions publiées](https://github.com/caroneloham/docker-tracer/releases).
2. Extrayez **tout** le ZIP dans un dossier où vous pouvez écrire.
3. Lancez **Docker-Tracer.cmd**.
4. Pour arrêter le serveur, utilisez **Fermer-Docker-Tracer.cmd**.

## Linux x64

1. Téléchargez et extrayez entièrement l’archive Linux depuis les [versions publiées](https://github.com/caroneloham/docker-tracer/releases).
2. Dans le dossier extrait, lancez `./Lancer-Docker-Tracer.sh`.
3. Pour arrêter le serveur, lancez `./Fermer-Docker-Tracer.sh`.

Node.js est inclus. Linux x64 avec glibc 2.28 ou plus récent est requis. Les opérations locales sur les conteneurs demandent Docker Engine, Docker CLI, Docker Compose et les droits d’accès au moteur.

## Session et données

Utilisez le navigateur ouvert par le lanceur ou l’adresse complète qu’il affiche. Le serveur écoute sur `127.0.0.1:4310` et l’adresse initiale active une session locale protégée. Gardez cette adresse privée.

Les données et journaux sont conservés dans `data/`, à côté de l’application. Pour tous les prérequis, voir les instructions [Windows](https://github.com/caroneloham/docker-tracer/blob/main/packaging/README.md) et [Linux](https://github.com/caroneloham/docker-tracer/blob/main/packaging/README-Linux.md).

En cas de problème, consultez le [guide de dépannage](https://github.com/caroneloham/docker-tracer/wiki/Depannage).
