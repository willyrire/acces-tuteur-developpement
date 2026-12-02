# Tests de base de données

## Isolation obligatoire

Utiliser une instance MariaDB locale ou CI, une base `accestuteur_test` et un utilisateur dédié limité à cette base. Ne jamais importer les données de production. Le garde-fou existant de `DatabaseTestCase` vérifie le nom de la base, mais pas le serveur : les permissions et l'isolation réseau restent nécessaires.

Exemple `.env.testing` (ne pas committer le mot de passe) :

```dotenv
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=accestuteur_test
DB_USER=accestuteur_test
DB_PASSWORD=CHANGE_ME
```

Le bootstrap existant charge Composer et `.env.testing`. Vérifier les variables déjà exportées avant toute exécution. Créer la base et appliquer les migrations officielles dans leur ordre, y compris les index, clés étrangères, valeurs par défaut et attributs AUTO_INCREMENT. Ne pas désactiver les contraintes pour faciliter les tests.

## Cycle d'un test

1. `parent::setUp()` ouvre une transaction.
2. Les fixtures créent uniquement les lignes nécessaires.
3. Le code réel est exécuté et ses effets vérifiés.
4. `tearDown()` annule la transaction si elle est encore active.

Les compteurs AUTO_INCREMENT ne sont pas nécessairement restaurés. Les DDL ordinaires (ALTER, CREATE TABLE, TRUNCATE) peuvent provoquer un commit implicite : les exécuter hors des tests transactionnels. Les tables temporaires ont des règles différentes et doivent être supprimées explicitement. Chaque worker parallèle doit disposer de sa propre base et d'un garde-fou adapté.

## Contrat du schéma

Maintenir `tests/Fixtures/schema-contract.json` à partir des migrations vérifiées. Les tests de schéma doivent couvrir colonnes, types, nullabilité, clés primaires, index uniques et clés étrangères selon le contrat réel. Ne pas inventer une contrainte absente des migrations.

Exemple de contrôle ciblé (dans une classe héritant de DatabaseTestCase) :

```php
public function testProductFeatureIdIsGenerated(): void
{
    $statement = $this->database()->prepare(
        'SELECT COLUMN_KEY, EXTRA FROM information_schema.COLUMNS
         WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = ? AND COLUMN_NAME = ?'
    );
    $statement->execute(['product_features', 'id']);
    $column = $statement->fetch(\PDO::FETCH_ASSOC);
    self::assertIsArray($column);
    self::assertSame('PRI', $column['COLUMN_KEY']);
    self::assertStringContainsString('auto_increment', $column['EXTRA']);
}
```

Ce contrat suppose que l'identifiant de fonctionnalité est généré par MariaDB, conformément à `insertAndGetId()`.

## Diagnostic du schéma

```sql
SELECT DATABASE();
SHOW CREATE TABLE product_features;
SHOW INDEX FROM product_features;
SELECT id, COUNT(*) AS occurrences
FROM product_features GROUP BY id HAVING COUNT(*) > 1;
```

Si une clé primaire ou AUTO_INCREMENT manque, comparer les migrations et le schéma attendu. Pour une table sans clé primaire dont `id` est INT UNSIGNED, une migration possible, après vérification des doublons, dépendances et valeurs existantes, est :

```sql
ALTER TABLE product_features
    ADD PRIMARY KEY (id),
    MODIFY COLUMN id INT UNSIGNED NOT NULL AUTO_INCREMENT;
```

Appliquer uniquement si ce contrat est confirmé; ne pas exécuter automatiquement sur la production. Corriger la source du schéma, pas seulement la base locale.
