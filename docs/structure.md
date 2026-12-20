# Structure du dépôt DES+Linux

Cette arborescence décrit le dépôt Git, en cohérence avec la section « Arborescence » du [README principal](../README.md). Les répertoires contenant uniquement un `.gitkeep` sont des espaces réservés : ils ne représentent pas des fonctionnalités déjà implémentées.

```text
DES-Linux/
├── .github/
│   ├── workflows/
│   │   └── README.md
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   ├── PULL_REQUEST_TEMPLATE/
│   │   └── pull_request_template.md
│   ├── CODEOFCONDUCT.md
│   ├── CODEOWNERS
│   ├── CONTRIBUTING.md
│   ├── README.md
│   ├── SECURITY.md
│   └── SUPPORT.md
├── assets/
│   ├── banners/.gitkeep
│   ├── diagrams/.gitkeep
│   ├── icons/.gitkeep
│   └── README.md
├── cloud/
│   ├── pipelines/.gitkeep
│   ├── profiles/.gitkeep
│   ├── sync/.gitkeep
│   └── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── CHANGELOG.md
│   ├── CLOUD.md
│   ├── OPS_MESH.md
│   ├── README.md
│   ├── ROADMAP.md
│   ├── SECURITY.md
│   ├── architecture.md
│   └── structure.md
├── mesh/
│   ├── distributed-ops/.gitkeep
│   ├── nodes/.gitkeep
│   ├── supervisor/.gitkeep
│   └── README.md
├── modules/
│   ├── cloud-sync/.gitkeep
│   ├── ops-core/.gitkeep
│   ├── ops-mesh/.gitkeep
│   ├── quantum-lite/.gitkeep
│   └── README.md
├── ops/
│   ├── diagnostics/.gitkeep
│   ├── logs/.gitkeep
│   ├── monitor/.gitkeep
│   └── README.md
├── test/
│   ├── cloud-tests/.gitkeep
│   ├── mesh-tests/.gitkeep
│   ├── ops-tests/.gitkeep
│   └── README.md
├── tests/
│   └── README.md
└── README.md
```

## Rôle des répertoires

- **`.github/`** — consignes de contribution, sécurité et modèles GitHub. Aucun workflow d’intégration continue n’est défini pour le moment.
- **`assets/`** — emplacements réservés aux icônes, schémas et bannières du projet.
- **`cloud/`** — emplacements réservés à la synchronisation, aux profils et aux pipelines cloud.
- **`docs/`** — documentation de référence : architecture, sécurité, cloud, mesh, structure et historique.
- **`mesh/`** — emplacements réservés aux nœuds, aux opérations distribuées et à la supervision.
- **`modules/`** — emplacements réservés aux modules OPS-Core, OPS-Mesh, Quantum-Lite et Cloud-Sync.
- **`ops/`** — emplacements réservés au monitoring, aux journaux et aux diagnostics.
- **`test/`** — emplacements réservés aux scénarios de tests OPS, Cloud et Mesh.
- **`tests/`** — documentation de test déjà présente dans le dépôt ; conservée pour compatibilité.

Les dossiers réservés seront peuplés au fur et à mesure que les composants et tests correspondants seront ajoutés.
