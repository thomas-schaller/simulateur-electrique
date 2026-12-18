# ADR 0002 — Bibliothèques C#

Date : 18 décembre 2026

Statut : accepté.

## Décision
- Math.NET Numerics pour la résolution numérique, encapsulée derrière un port indépendant de la bibliothèque.
- UnitsNet pour les grandeurs physiques typées et conversions, directement utilisable dans le domaine. Les invariants électriques restent sous la responsabilité du domaine.
- NUnit pour les tests unitaires et paramétrés.
- NSubstitute pour les doublures de test lorsque nécessaires.

## Alternatives
CSparse.NET pourra être envisagée pour les grandes matrices creuses. xUnit, MSTest et Moq ne sont pas retenus. Le développement spécifique de types d'unités est écarté au profit d'UnitsNet.

## Conséquences
Les identifiants externes restent en anglais ; les identifiants propres au projet sont en français. Le domaine reste indépendant de Godot. Le solveur doit distinguer incompatibilités et indéterminations ; Math.NET ne suffit pas à définir leur sens physique. Les versions des dépendances seront choisies après confirmation de la version exacte de Godot .NET et du SDK compatible. System.Text.Json reste une proposition à confirmer.

## Versions sélectionnées le 18 décembre 2026

| Package | Version |
|---|---|
| [MathNet.Numerics](https://www.nuget.org/packages/MathNet.Numerics/5.0.0) | 5.0.0 |
| [UnitsNet](https://www.nuget.org/packages/UnitsNet/5.75.1) | 5.75.1 |
| [NUnit](https://www.nuget.org/packages/NUnit/5.0.0) | 5.0.0 |
| [NSubstitute](https://www.nuget.org/packages/NSubstitute/6.2.0) | 6.2.0 |
| [NUnit3TestAdapter](https://www.nuget.org/packages/NUnit3TestAdapter/6.4.0) | 6.4.0 |
| [Microsoft.NET.Test.Sdk](https://www.nuget.org/packages/Microsoft.NET.Test.Sdk/18.13.0) | 18.13.0 |

Compatibilité de framework vérifiée sur NuGet Gallery ; restauration et tests combinés à effectuer lors de l'initialisation.
