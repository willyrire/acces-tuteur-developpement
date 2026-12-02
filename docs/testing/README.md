# Standards de tests — Accès Tuteur

Ce référentiel définit les pratiques communes de validation du logiciel. Il s'applique aux nouveaux modules et aux modifications des modules existants. Les exemples PHP concernent l'API; les autres dépôts adaptent les outils à leur environnement.

| Document | Contenu |
|---|---|
| [Stratégie](testing-strategy.md) | Niveaux, organisation, couverture et critères de fusion |
| [Tests unitaires](unit-tests.md) | PHPUnit, modèles, exceptions, jeux de données et QueryBuilder |
| [Tests d'intégration](integration-tests.md) | Repositories, QueryExecutor, services et transactions |
| [Base de données](database-testing.md) | Isolation, migrations, contraintes et fixtures |
| [Exécution et CI](continuous-integration.md) | Composer, PHPUnit, GitHub Actions et diagnostic |
| [Régressions](regression-testing.md) | Procédure et exemples issus du module Features |

## Démarrage rapide (API)

```bash
composer install
composer test
vendor/bin/phpunit --filter ProductFeatureOwnedTest
```

Avant la suite d'intégration, configurer une MariaDB dédiée et appliquer les migrations. Voir [Base de données](database-testing.md). Les commandes supposent que Composer et PHPUnit sont configurés dans le dépôt API.

## Règles essentielles

- Tester le code réel chargé par Composer, jamais une copie du code source.
- Un test doit être reproductible, indépendant et explicite.
- Ne jamais utiliser les données ou les identifiants de production.
- Toute correction de bug doit être accompagnée d'un test de régression lorsque possible.
- Une pull request ne doit pas introduire d'échec; tout test ignoré doit avoir une justification.

Les configurations spécifiques, migrations et classes de support restent dans `acces-tuteur-api`. Ce dossier décrit les standards communs; les exemples sont à adapter aux signatures et versions effectivement installées.
