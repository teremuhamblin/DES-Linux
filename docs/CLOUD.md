# Cloud et synchronisation — DES+Linux

Cette page décrit les objectifs du volet cloud. Aucun service de synchronisation ni pipeline cloud fonctionnel n’est actuellement livré dans ce dépôt.

## Objectifs

- Prévoir une synchronisation contrôlée entre composants autorisés.
- Séparer les profils et les environnements afin de réduire les accès involontaires.
- Concevoir les pipelines pour qu’ils soient auditables et limités aux tâches nécessaires.
- Documenter les données transférées, leur durée de conservation et les mécanismes de protection.

## Organisation prévue

- `cloud/sync/` — espace réservé à la synchronisation.
- `cloud/profiles/` — espace réservé aux profils et paramètres d’environnement.
- `cloud/pipelines/` — espace réservé aux définitions de pipelines.

Les exigences cryptographiques devront être définies et vérifiées avant toute utilisation réelle. Les références à AES-256 dans les documents du projet sont des objectifs, pas la preuve d’une implémentation.

Voir aussi [Architecture](ARCHITECTURE.md), [Sécurité](SECURITY.md) et [structure du dépôt](structure.md).
