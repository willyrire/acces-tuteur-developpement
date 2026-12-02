# Exécution et intégration continue

## Configuration locale

Installer les dépendances de développement avec `composer install`. Dans composer.json, fusionner les entrées suivantes avec la configuration existante (ne pas écraser les autres mappings et scripts) :

```json
{
  "autoload-dev": { "psr-4": { "Tests\\": "tests/" } },
  "scripts": { "test": "phpunit" }
}
```

Le mapping de production `Main\\Accesstuteur\\` doit continuer de pointer vers le code source. Exemple minimal de `phpunit.xml.dist` à adapter à la version installée :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit bootstrap="tests/bootstrap.php" colors="true">
    <testsuites>
        <testsuite name="Unit"><directory>tests/Unit</directory></testsuite>
        <testsuite name="Integration"><directory>tests/Integration</directory></testsuite>
    </testsuites>
</phpunit>
```

```bash
composer dump-autoload
composer test
vendor/bin/phpunit --testsuite Unit
vendor/bin/phpunit --testsuite Integration
vendor/bin/phpunit --filter ProductFeatureRepositoryTest
vendor/bin/phpunit --list-tests
```

Sous PowerShell, utiliser au besoin `vendor\bin\phpunit.bat`. Les noms de suites supposent la configuration XML ci-dessus.

## GitHub Actions

Exemple de workflow à placer dans le dépôt API, ou à transformer en workflow réutilisable dans `acces-tuteur-developpement`. Les versions PHP et MariaDB sont illustratives; les aligner sur la production. Le chemin de migration est un emplacement proposé, non un fichier existant vérifié. Il doit être remplacé par le véritable processus d'initialisation avant activation.

```yaml
name: API tests
on:
  pull_request:
    branches: [main, dev]
  push:
    branches: [main, dev]
permissions:
  contents: read
jobs:
  tests:
    runs-on: ubuntu-latest
    services:
      mariadb:
        image: mariadb:11.4
        env:
          MARIADB_ROOT_PASSWORD: ci-root-only
          MARIADB_DATABASE: accestuteur_test
          MARIADB_USER: accestuteur_test
          MARIADB_PASSWORD: ci-test-only
        ports:
          - 3306:3306
        options: >-
          --health-cmd="healthcheck.sh --connect --innodb_initialized"
          --health-interval=10s --health-timeout=5s --health-retries=10
    env:
      DB_HOST: 127.0.0.1
      DB_PORT: 3306
      DB_NAME: accestuteur_test
      DB_USER: accestuteur_test
      DB_PASSWORD: ci-test-only
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
          extensions: pdo_mysql
          coverage: none
      - run: composer install --no-interaction --prefer-dist
      - name: Configure test environment
        run: |
          printf 'DB_HOST=%s\nDB_PORT=%s\nDB_NAME=%s\nDB_USER=%s\nDB_PASSWORD=%s\n' "$DB_HOST" "$DB_PORT" "$DB_NAME" "$DB_USER" "$DB_PASSWORD" > .env.testing
      - name: Initialize schema
        run: |
          sudo apt-get update
          sudo apt-get install -y mariadb-client
          mariadb -h "$DB_HOST" -P "$DB_PORT" -u "$DB_USER" --password="$DB_PASSWORD" "$DB_NAME" < database/schema.sql
      - run: vendor/bin/phpunit --log-junit junit.xml
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: phpunit-results
          path: junit.xml
          if-no-files-found: warn
```

Les mots de passe ci-dessus sont exclusivement destinés au conteneur jetable de CI. Ne pas y substituer des secrets de production. Épingler les actions par SHA selon la politique de sécurité du projet. Configurer les checks obligatoires dans les règles de protection des branches une fois le workflow validé.

## Lire les résultats

`Errors` indique une exception inattendue ou une erreur d'exécution; `Failures` une assertion non satisfaite; `Skipped` un test volontairement non exécuté. Examiner le premier message et la stack trace, puis relancer le test ciblé. Ne pas utiliser `continue-on-error` pour masquer un échec. La couverture nécessite un driver tel que Xdebug ou PCOV et une configuration source adaptée.
