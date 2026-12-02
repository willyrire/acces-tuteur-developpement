# Tests de régression

## Procédure

1. Reproduire le bug avec le plus petit test pertinent.
2. Vérifier que le test échoue pour la raison attendue.
3. Corriger le code ou le schéma, sans affaiblir l'assertion.
4. Relancer le test puis la suite complète.
5. Conserver le test et expliquer le contrat dans la pull request.

## Cas observés dans Features

| Régression | Cause | Protection |
|---|---|---|
| `false` et `'0'` rejetés | Négation du résultat de filter_var | DataProvider avec comparaison stricte |
| Nombre zéro rejeté | Test de vérité et combinaison incorrecte de filtres | Cas `0` attendu `0.0` |
| Fonctionnalité dupliquée dans un contexte | Une entrée créée par ligne de jointure | Deux produits associés à une seule fonctionnalité |
| Création SQL impossible | Identifiant sans AUTO_INCREMENT ni clé primaire dans le schéma inspecté | Test de création et contrat de schéma |

## Exemple : booléens

```php
// Incorrect : false est une valeur métier valide.
$invalid = !filter_var($value, FILTER_VALIDATE_BOOLEAN, FILTER_NULL_ON_FAILURE);

// Correct pour le contrat de conversion actuel :
$invalid = filter_var($value, FILTER_VALIDATE_BOOLEAN, FILTER_NULL_ON_FAILURE) === null;
```

PHP accepte également certaines chaînes comme `yes`, `no` et la chaîne vide avec ce filtre. Si le contrat métier doit les refuser, ajouter une validation explicite et les cas de test correspondants. Ne pas supposer que `null` est invalide sans définir son traitement.

## Exemple : regroupement SQL

Préparer une fonctionnalité et deux produits via les fixtures SQL. Appeler `getAllByContext` et vérifier une seule entrée pour cette fonctionnalité, avec deux associations. Vérifier aussi le cas sans produit et l'exclusion des autres contextes. Le format exact des associations doit suivre le contrat public du repository.

## Exemple : stockage et valeur métier

Un booléen `false` doit rester `false` dans le domaine. Si la colonne SQL stocke une chaîne, le mapper de persistance doit produire `'0'`, puis l'hydratation doit restituer `false`. Tester le round-trip en base et le type retourné. Ne pas utiliser un cast direct `(string) false`, qui donne une chaîne vide.

## Modèle de description de PR

```markdown
### Comportement corrigé
Décrire le bug et son impact.

### Validation
- [ ] Test de régression ajouté et reproduit avant correction
- [ ] Tests ciblés réussis
- [ ] Suite complète réussie
- [ ] Contrat SQL / migrations vérifiés si applicable

### Risques et limites
Indiquer les cas non couverts et les tests ignorés justifiés.
```
