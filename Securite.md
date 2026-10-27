# Sécurité

## Signaler un problème en privé

Utilisez **[Report a vulnerability](https://github.com/caroneloham/docker-tracer/security/advisories/new)**. Ne publiez pas de secret ou de preuve exploitable dans une issue publique.

Indiquez la version, le système, le mode d’exécution, les étapes minimales de reproduction et l’impact observé. Utilisez un exemple de test sans données privées.

La [politique SECURITY.md](https://github.com/caroneloham/docker-tracer/blob/main/SECURITY.md) décrit le périmètre et les limites à préserver.

## Suivi automatique du dépôt

- **Dependabot alerts** signale les vulnérabilités connues dans les dépendances reconnues par GitHub.
- **CodeQL** analyse le code avec la suite de requêtes étendue, lors des événements pris en charge et selon la planification hebdomadaire de GitHub.
- Les [alertes de sécurité du dépôt](https://github.com/caroneloham/docker-tracer/security) permettent au responsable de suivre les résultats. Leur visibilité dépend des droits GitHub.

Ces contrôles complètent les tests et les revues. Une analyse terminée sans erreur n’est pas une garantie d’absence de vulnérabilité.

## Utilisation locale

Gardez le serveur sur `127.0.0.1`, protégez les dossiers d’état et les clés d’API/SSH, et sauvegardez vos projets avant les changements sur une infrastructure réelle. L’atelier navigateur et l’application locale n’ont pas les mêmes droits ni les mêmes fonctions.
