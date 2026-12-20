# OPS Mesh — DES+Linux

L’OPS Mesh est le concept de coordination distribuée du projet. Les nœuds, le superviseur et les services de communication ne sont pas encore implémentés dans ce dépôt.

## Modèle envisagé

- **Nœuds** : exécutent à terme des tâches locales autorisées et rapportent leur état.
- **Distributed OPS** : coordonne les tâches entre nœuds sans supposer qu’ils sont toujours disponibles.
- **Superviseur** : agrège l’état, détecte les interruptions et expose des informations opérationnelles.

## Principes de conception

- Authentifier les nœuds et limiter leurs permissions.
- Protéger les échanges, vérifier les données reçues et gérer les échecs de connexion.
- Éviter qu’un seul nœud ou superviseur soit une dépendance non documentée.
- Rendre les changements d’état et erreurs auditables sans exposer de secrets.

## Organisation prévue

- `mesh/nodes/` — espace réservé aux composants de nœud.
- `mesh/distributed-ops/` — espace réservé à la coordination distribuée.
- `mesh/supervisor/` — espace réservé à la supervision.

Voir [Sécurité](SECURITY.md), [Cloud](CLOUD.md) et [structure du dépôt](structure.md).
