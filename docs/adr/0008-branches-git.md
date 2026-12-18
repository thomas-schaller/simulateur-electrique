# ADR-0008 — Stratégie de branches Git

- Statut : Accepté
- Date : 2026-12-18

## Contexte

Séparer développement et état stable.

## Décision

Conserver main comme branche stable et utiliser implementation pour le développement. Effectuer des commits réguliers suivant les cycles TDD.

## Conséquences

La branche implementation sera créée lors de l'initialisation ; aucune règle de protection supplémentaire n'est imposée.
