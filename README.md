# Bibi Séjours — Documentation de réservation

Auteur : Brice LABEJOF.

**Objectif :** documenter, avec des diagrammes Mermaid versionnés, le fonctionnement de la réservation d'un site fictif de locations saisonnières en Martinique, afin qu'un développeur sache quand une réservation est confirmée et qu'un testeur sache quels cas vérifier.

**Limites :** les règles R01 à R10 du contrat du TP sont les exigences de l'exercice, pas un système de paiement réel. Aucune implémentation, aucun paiement réel, aucune donnée client. Montants en centimes (euro), calcul tarifaire hors périmètre. Événements traités un par un : pas de réponse de paiement tardive, de panne, de remboursement ni de concurrence. L'annulation d'une réservation confirmée est hors périmètre. Le modèle ne prouve pas l'absence de doubles réservations dans une vraie base de données. Les scénarios sont des spécifications de tests, pas des résultats.

## Navigation

- [Parcours](docs/01-parcours.md) : flowchart du parcours interactif
- [Séquence](docs/02-sequence.md) : échanges Client, Navigateur, API, Stockage, Paiement
- [États](docs/03-etats.md) : cycle de vie d'une réservation
- [Classes](docs/04-classes.md) : modèle objet métier
- [Vérifications et revue](docs/05-verification.md) : corrections, scénarios, traçabilité, revue

## Environnement de rendu

Outil et version : Mermaid CLI 11.16.0 (contrôle de syntaxe et rendu SVG). Aperçu Markdown de VS Code : à compléter avec votre version.

Plateforme cible et date de vérification : à compléter après vérification réelle du rendu sur GitHub ou GitLab (date : à renseigner).

## État du travail

Les quatre diagrammes principaux sont construits. Les scénarios sont des spécifications de tests, non des résultats de tests exécutés. Les prolongements P1 à P3 ne sont pas traités.
