# Tests unitaires

## Modèle métier

Créer `tests/Unit/Modules/Features/Domain/Models/ProductFeatureOwnedTest.php`. Importer la classe de `src/` via son namespace Composer. Ne pas redéfinir le modèle dans les tests.

```php
<?php

declare(strict_types=1);

namespace Tests\Unit\Modules\Features\Domain\Models;

use PHPUnit\Framework\TestCase;
use PHPUnit\Framework\Attributes\DataProvider;
use Main\Accesstuteur\Modules\Features\Domain\Models\ProductFeatureOwned;
use Main\Accesstuteur\Modules\Features\Domain\Exceptions\ProductFeatureOwned\InvalidValueForFeatureTypeException;

final class ProductFeatureOwnedTest extends TestCase
{
    #[DataProvider('validValues')]
    public function testAcceptsAndNormalizesValidValues(
        string $type, mixed $input, mixed $expected
    ): void {
        // Arrange / Act
        $owned = new ProductFeatureOwned(1, 2, $input, $type, true);

        // Assert
        self::assertSame($expected, $owned->getValue());
    }

    public static function validValues(): iterable
    {
        yield 'false' => ['boolean', false, false];
        yield 'stored false' => ['boolean', '0', false];
        yield 'zero' => ['number', 0, 0.0];
        yield 'decimal' => ['number', '12.5', 12.5];
        yield 'text' => ['text', 'hello', 'hello'];
    }

    public function testRejectsInvalidBoolean(): void
    {
        $this->expectException(InvalidValueForFeatureTypeException::class);
        new ProductFeatureOwned(1, 2, 'invalid', 'boolean', true);
    }
}
```

Les attributs DataProvider nécessitent une version compatible de PHPUnit (10+). `assertSame` distingue `false`, `0`, `0.0` et `'0'`. Pour les exceptions, préparer les fixtures avant `expectException` afin de ne pas accepter une exception provenant d'une autre opération.

## QueryBuilder

Le constructeur SQL est testable sans MariaDB. Vérifier le SQL généré, les paramètres liés et les identifiants invalides. Exemple à ajouter à `QueryBuilderTest` :

```php
public function testUpdateManyBindsValues(): void
{
    $query = new QueryBuilder(new SqlIdentifierValidator());
    $query->updateMany('product_features', 'id', 'position', [12 => 0, 15 => 1]);

    self::assertStringContainsString('CASE id', $query->getSql());
    self::assertStringContainsString('WHERE', $query->getSql());
    self::assertSame([12, 0, 15, 1, 12, 15], array_values($query->getParameters()));
}
```

Importer `QueryBuilder` et `SqlIdentifierValidator` depuis `Main\Accesstuteur\Infrastructure\Query`. L'ordre des paramètres ci-dessus correspond à l'implémentation actuelle décrite (CASE puis WHERE IN); si le builder change, privilégier un test de correspondance placeholders/valeurs plutôt qu'un ordre arbitraire. Compléter par un test réel SQL.

```php
public function testUpdateManyRejectsEmptyValues(): void
{
    $query = new QueryBuilder(new SqlIdentifierValidator());
    $this->expectException(\InvalidArgumentException::class);
    $query->updateMany('product_features', 'id', 'position', []);
}
```

## Doubles de test

Utiliser un stub pour contrôler une dépendance injectée et un mock lorsque l'interaction elle-même fait partie du contrat. Ne pas mocker le modèle testé ni copier sa logique. Pour les services construisant eux-mêmes leurs repositories, préférer un test d'intégration ou introduire une interface injectable avant de tester isolément.

## À éviter

Tests dépendant de l'heure réelle, du réseau, d'un ordre d'exécution ou de valeurs aléatoires non maîtrisées. Pour les calculs flottants approximatifs, utiliser `assertEqualsWithDelta`; pour les conversions exactes du modèle Features, `assertSame` reste adapté.
