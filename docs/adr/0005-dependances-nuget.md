# ADR-0005 — Centralisation des dépendances NuGet

- Statut : Accepté
- Date : 2026-12-18

## Contexte

Éviter la divergence des versions entre projets.

## Décision

Utiliser Directory.Packages.props avec ManagePackageVersionsCentrally activé. Déclarer les versions communes dans PackageVersion et les références sans version dans les projets lorsque compatible avec le SDK Godot.

## Conséquences

Versions stables sélectionnées le 18 décembre 2026 d'après NuGet Gallery ; compatibilité déclarée avec net10.0. La restauration et les tests combinés restent à effectuer.

| Package | Version |
|---|---|
| [MathNet.Numerics](https://www.nuget.org/packages/MathNet.Numerics/5.0.0) | 5.0.0 |
| [UnitsNet](https://www.nuget.org/packages/UnitsNet/5.75.1) | 5.75.1 |
| [NUnit](https://www.nuget.org/packages/NUnit/5.0.0) | 5.0.0 |
| [NSubstitute](https://www.nuget.org/packages/NSubstitute/6.2.0) | 6.2.0 |
| [NUnit3TestAdapter](https://www.nuget.org/packages/NUnit3TestAdapter/6.4.0) | 6.4.0 |
| [Microsoft.NET.Test.Sdk](https://www.nuget.org/packages/Microsoft.NET.Test.Sdk/18.13.0) | 18.13.0 |
