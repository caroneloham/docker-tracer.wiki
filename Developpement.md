# Développer Docker Tracer

Node.js 24 est recommandé. Le [guide du dépôt](https://github.com/caroneloham/docker-tracer/blob/main/docs/Developper.md) détaille les tests, les constructions et les archives Windows/Linux.

```sh
git clone https://github.com/caroneloham/docker-tracer.git
cd docker-tracer
npm ci
npm test
npm run build
npm start
```

`npm start` affiche une adresse complète qui active la session locale. Le serveur doit rester local. Les données sont placées dans `data/`, ignoré par Git.

## Atelier navigateur

```sh
npm run build:browser
```

Le résultat est écrit dans `dist-browser/`. Le mode navigateur utilise l’atelier Compose et doit garder les appels au moteur Docker désactivés.

## Vérifier et contribuer

Les tests unitaires et API ne nécessitent pas tous Docker. Les tests d’intégration portant le suffixe `.docker.integration.mjs` demandent un environnement Docker de test. Consultez [VERIFICATION.md](https://github.com/caroneloham/docker-tracer/blob/main/VERIFICATION.md) avant d’interpréter leurs résultats.

Vous pouvez ouvrir une [issue](https://github.com/caroneloham/docker-tracer/issues) ou proposer une pull request. Les vulnérabilités doivent être signalées [en privé](https://github.com/caroneloham/docker-tracer/security/advisories/new).
