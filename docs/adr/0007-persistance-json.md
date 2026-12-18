# ADR-0007 — Persistance JSON des schémas électriques

- Statut : Accepté
- Date : 2026-12-18

## Contexte

Le joueur doit pouvoir sauvegarder un circuit et le retrouver lors d'une session ultérieure. Le modèle électrique et sa représentation graphique sont distincts.

## Décision

Pour la V1, utiliser des fichiers JSON et System.Text.Json, fourni par .NET, sans base de données. Le format de sauvegarde sera versionné ; son schéma détaillé reste à définir.

Sauvegarder :

- Les composants, leurs identifiants, caractéristiques physiques, connexions et états (interrupteurs, sources, protections).
- Les caractéristiques des fils physiques, notamment leurs longueurs.
- La représentation graphique : positions sur la grille, orientations, tracés des fils, points de changement de direction, jonctions et annotations.

Les résultats dérivés de la simulation (tensions, intensités, puissances et diagnostics) ne sont pas persistés ; ils sont recalculés au chargement.

## Architecture

L'application définit un port de persistance pour sauvegarder et charger les schémas. Un adaptateur d'infrastructure implémente ce port avec System.Text.Json et des DTO dédiés. Le domaine reste indépendant du JSON, du système de fichiers et de Godot.

## Conséquences

Les fichiers sont lisibles et partageables. Le format versionné facilite les évolutions futures. Une solution telle que SQLite pourra être étudiée si les besoins de gestion des bâtiments deviennent plus complexes, sans modifier les règles métier. Le choix du format JSON ne concerne pas la représentation interne des circuits pendant la simulation.
