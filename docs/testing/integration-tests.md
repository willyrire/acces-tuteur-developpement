# Tests d'intégration

## Repository réel

Les tests de repository utilisent les classes réelles, le QueryBuilder et le QueryExecutor de `src/`. `RepositoryTestCase` fournit les helpers `seed`, `rows`, `scalar`, `assertCountRows` et des fixtures métier.

```php
<?php

declare(strict_types=1);

namespace Tests\Integration\Modules\Features\Infrastructure\Repository;

use Tests\Integration\Repositories\RepositoryTestCase;
use Main\Accesstuteur\Modules\Features\Infrastructure\Repository\ProductFeatureRepository;
use Main\Accesstuteur\Modules\Features\Domain\Models\ProductFeature;

final class ProductFeatureRepositoryTest extends RepositoryTestCase
{
    private ProductFeatureRepository $repository;

    protected function setUp(): void
    {
        parent::setUp();
        $this->repository = new ProductFeatureRepository($this->database());
    }

    public function testCreateProductFeature(): void
    {
        $id = $this->repository->createProductFeature(
            new ProductFeature(0, 'test-context', 4, 'Created', 'text')
        );
        self::assertGreaterThan(0, $id);
        $rows = $this->rows(
            'SELECT name, position FROM product_features WHERE id = ?', [$id]
        );
        self::assertCount(1, $rows);
        self::assertSame('Created', $rows[0]['name']);
        self::assertSame(4, (int) $rows[0]['position']);
    }

    public function testDeleteProductFeature(): void
    {
        $this->seed('product_features', [
            'id' => 810401, 'context' => 'test-context',
            'position' => 1, 'name' => 'Feature', 'type' => 'text',
        ]);
        $this->repository->deleteProductFeature(810401);
        $this->assertCountRows(0, 'product_features', 'id', 810401);
    }
}
```

Ce fichier est un exemple autonome, pas un remplacement de la suite existante. Préparer les données indépendamment du repository testé et vérifier les écritures via SQL direct. Ainsi, deux méthodes erronées ne peuvent pas facilement masquer leurs défauts mutuels.

## QueryExecutor : iterate

Exemple de méthode à intégrer dans `QueryExecutorTest`, qui dispose déjà d'une table temporaire `query_test`, d'un executor et d'un helper `query()` :

```php
public function testIterateReturnsRowsInOrder(): void
{
    $this->database()->exec("INSERT INTO query_test (name) VALUES ('A'), ('B')");
    $query = new CompiledQuery('SELECT name FROM query_test ORDER BY id', []);
    $result = $this->executor->iterate($query);
    self::assertInstanceOf(\Generator::class, $result);
    self::assertSame([['name' => 'A'], ['name' => 'B']], iterator_to_array($result));
}
```

Adapter les fixtures si le setUp insère déjà des lignes. Tester aussi le résultat vide et les paramètres liés. Un générateur évite de matérialiser toutes les lignes en PHP, mais PDO MySQL peut encore mettre le résultat en mémoire côté driver; ne pas en déduire une consommation mémoire constante.

## Transactions et services

`DatabaseTestCase` démarre une transaction dans `setUp` et effectue un rollback dans `tearDown`. Les tables InnoDB permettent cette isolation. Ne pas appeler directement un service qui démarre ou valide sa propre transaction dans ce harness : PDO ne supporte pas les transactions imbriquées natives. Utiliser un harness distinct avec base jetable et nettoyage explicite, ou un gestionnaire de transactions avec savepoints conçu pour cela.

## Cas complexes

Pour `massUpdatePositions`, vérifier les positions finales, les lignes hors contexte, les entrées vides et l'atomicité. Pour `getAllByContext`, créer une fonctionnalité associée à deux produits et vérifier une seule entrée avec deux associations. Pour les webhooks Stripe, utiliser des événements synthétiques, tester le même identifiant deux fois et vérifier un seul effet métier. La concurrence réelle nécessite plusieurs connexions et des fixtures visibles hors transaction; ne jamais appeler Stripe en mode live.
