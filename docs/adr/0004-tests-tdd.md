# ADR-0004 — Tests et TDD strict

- Statut : Accepté
- Date : 2026-12-18

## Contexte

Développer progressivement les règles électriques.

## Décision

Créer sous tests/ les projets SimulateurElectrique.Domaine.Tests, .Application.Tests et .Infrastructure.Tests. Utiliser NUnit et NSubstitute selon les besoins. Appliquer Red–Green–Refactor, tests déterministes et tolérances numériques explicites.

## Conséquences

Les tests métier ne nécessitent pas Godot ; les tests d'intégration graphique restent à définir.
