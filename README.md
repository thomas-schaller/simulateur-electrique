# Simulateur électrique

Jeu éducatif de conception, simulation et diagnostic de circuits électriques. À terme : installation et rénovation virtuelle de logements.

Godot + C#, moteur physique indépendant, projet en français.

- [Conception](docs/conception.md)
- [Architecture](docs/architecture.md)
- [ADR 0001](docs/adr/0001-fondations.md)
- [ADR 0002 — Bibliothèques C#](docs/adr/0002-bibliotheques-csharp.md)
- [Feuille de route](docs/feuille-de-route.md)
- [Conventions](docs/conventions.md)

V1 : courant continu stationnaire. V2 : diodes et LED obligatoires. Ne constitue pas un outil de validation de sécurité réelle.

## Technologies retenues

Godot (édition .NET), C#, UnitsNet pour les grandeurs physiques, Math.NET Numerics pour le calcul numérique, NUnit pour les tests et NSubstitute pour les doublures de test. Versions exactes à confirmer.
