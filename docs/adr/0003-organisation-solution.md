# ADR-0003 — Organisation de la solution

- Statut : Accepté
- Date : 2026-12-18

## Contexte

Séparer physiquement les couches pour tester le domaine indépendamment du moteur.

## Décision

Créer les projets SimulateurElectrique.Domaine, .Application, .Infrastructure et .Godot sous src/, chacun avec son .csproj. Application dépend du domaine ; Infrastructure implémente les ports du domaine ou de l'application ; Godot compose les adaptateurs et appelle les cas d'utilisation. Le modèle schématique reste distinct du modèle électrique sans imposer un projet supplémentaire.

## Conséquences

Les frontières sont vérifiables par les références de projets.
