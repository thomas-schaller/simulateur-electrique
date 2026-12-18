# ADR-0005 — Centralisation des dépendances NuGet

- Statut : Accepté
- Date : 2026-12-18

## Contexte

Éviter la divergence des versions entre projets.

## Décision

Utiliser Directory.Packages.props avec ManagePackageVersionsCentrally activé. Déclarer les versions communes dans PackageVersion et les références sans version dans les projets lorsque compatible avec le SDK Godot.

## Conséquences

Les versions exactes des packages restent à vérifier avant initialisation.
