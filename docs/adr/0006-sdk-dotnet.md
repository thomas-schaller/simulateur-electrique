# ADR-0006 — SDK et configuration commune

- Statut : Accepté
- Date : 2026-12-18

## Contexte

Reproduire l'environnement de développement.

## Décision

Retenir Godot 4.8 stable édition .NET et le SDK .NET 10.0.116 installé et vérifié. Utiliser global.json pour définir le SDK et sa politique de mise à jour, et Directory.Build.props pour les propriétés communes.

## Conséquences

Le framework cible net10.0 est confirmé par le projet généré par Godot (Godot.NET.Sdk/4.8.0). C# 14 est la version par défaut. Le 18 décembre 2026, compilation dans Godot, exécution du script et dotnet build ont réussi sur le projet temporaire TestCSharp. La politique précise de roll-forward reste à définir.
