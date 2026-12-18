# ADR-0006 — SDK et configuration commune

- Statut : Accepté
- Date : 2026-12-18

## Contexte

Reproduire l'environnement de développement.

## Décision

Retenir Godot 4.8 stable édition .NET et le SDK .NET 10.0.116 installé et vérifié. Utiliser global.json pour définir le SDK et sa politique de mise à jour, et Directory.Build.props pour les propriétés communes.

## Conséquences

Le framework cible net10.0 et la compilation C# avec Godot restent à vérifier ; la politique précise de roll-forward reste à définir.
