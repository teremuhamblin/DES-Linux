# Sécurité — DES+Linux

Ce document présente les pratiques de sécurité visées par le projet. Il ne certifie pas l’implémentation ni la sécurité d’un composant qui n’est pas encore présent dans le dépôt.

## Principes

- Appliquer le moindre privilège et isoler les composants selon leurs besoins.
- Ne jamais enregistrer de secrets, jetons ou mots de passe dans le dépôt.
- Protéger les données en transit et au repos avec des mécanismes éprouvés et correctement configurés.
- Limiter l’exposition des journaux et éviter d’y écrire des données sensibles.
- Vérifier les dépendances, les entrées et les changements avant leur déploiement.

## Signalement

Pour signaler une vulnérabilité, ne la publiez pas dans une issue publique. Suivez les instructions du fichier [`.github/SECURITY.md`](../.github/SECURITY.md) afin de contacter les responsables de manière appropriée.

## État

Les répertoires applicatifs sont actuellement des espaces réservés. Toute mention de chiffrement, d’isolation ou d’audit dans les documents décrit un objectif de conception et non une garantie de sécurité déjà vérifiée.
