# Stratégie de tests

## Objectifs

Vérifier les contrats métier, prévenir les régressions et sécuriser les changements de schéma et d'infrastructure. Un test doit décrire un comportement observable, plutôt que reproduire l'algorithme de production.

## Niveaux

| Niveau | Cible | Dépendances |
|---|---|---|
| Unitaire | Modèles, value objects, règles métier, construction SQL | Aucune base ni réseau |
| Intégration | Repositories, exécution SQL, migrations, services | MariaDB de test, dépendances réelles nécessaires |
| Contrat | Schéma SQL, formats API, interfaces externes | Selon le contrat |
| Fonctionnel / E2E | Parcours utilisateur, autorisations, HTTP | Environnement isolé, services simulés si nécessaire |

Les tests E2E complètent les tests unitaires et d'intégration; leur présence dans le projet n'est pas présumée.

## Organisation modulaire

```text
tests/
├── bootstrap.php
├── Fixtures/
│   └── schema-contract.json
├── Unit/
│   ├── Infrastructure/Query/
│   └── Modules/Features/Domain/Models/
└── Integration/
    ├── DatabaseTestCase.php
    ├── Repositories/RepositoryTestCase.php
    ├── Query/
    ├── Schema/
    └── Modules/Features/Infrastructure/Repository/
```

Reproduire la structure des modules sous `Unit` et `Integration`. Les anciens tests peuvent être déplacés progressivement. Les helpers partagés ne doivent pas dépendre d'un module métier particulier.

## Priorités de couverture

Pour chaque comportement, considérer le cas nominal, les limites (0, false, chaîne vide, null selon le contrat), les entrées invalides, l'absence de résultat, les permissions et les effets secondaires. Pour les écritures SQL, vérifier aussi les lignes qui ne doivent pas être modifiées. Pour Billing, prioriser les doublons d'événements, l'idempotence, les transitions d'état et la concurrence.

La couverture de lignes est un indicateur, pas une preuve de qualité. Aucun seuil numérique obligatoire n'est fixé ici; il doit être décidé par l'équipe après mesure de référence.

## Convention de nommage

`ProductFeatureOwnedTest` teste `ProductFeatureOwned`. Une méthode comme `testRejectsInvalidValues` exprime un résultat observable. Les jeux de données portent des noms explicites. Préférer Arrange–Act–Assert et des assertions strictes.

## Critères de fusion

- Tests ciblés puis suite complète exécutés.
- Tests de régression ajoutés pour les bugs corrigés.
- Migrations et contrat de schéma mis à jour ensemble.
- Aucun secret, appel réel de paiement ou accès production.
- Échecs et tests ignorés examinés; pas de suppression d'assertion pour masquer un bug.

## Frontend et API HTTP

Pour React, tester les interactions visibles, états de chargement, erreurs et accessibilité; simuler les réponses réseau. Pour HTTP, vérifier statut, payload, authentification, permissions et absence d'effets de bord en cas de refus. Les outils frontend et le bootstrap HTTP doivent être documentés dans leurs dépôts respectifs.
