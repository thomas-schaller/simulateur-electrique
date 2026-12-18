# Simulateur électrique

Jeu éducatif de conception, simulation et diagnostic de circuits électriques. À terme : installation et rénovation virtuelle de logements.

Godot + C#, moteur physique indépendant, projet en français.

- [Conception](docs/conception.md)
- [Architecture](docs/architecture.md)
- [ADR 0001](docs/adr/0001-fondations.md)
- [ADR 0002 — Bibliothèques C#](docs/adr/0002-bibliotheques-csharp.md)
- [ADR 0003 — Organisation de la solution](docs/adr/0003-organisation-solution.md)
- [ADR 0004 — Tests et TDD strict](docs/adr/0004-tests-tdd.md)
- [ADR 0005 — Centralisation des dépendances NuGet](docs/adr/0005-dependances-nuget.md)
- [ADR 0006 — SDK et configuration commune](docs/adr/0006-sdk-dotnet.md)
- [ADR 0007 — Persistance JSON](docs/adr/0007-persistance-json.md)
- [ADR 0008 — Stratégie de branches Git](docs/adr/0008-branches-git.md)
- [Feuille de route](docs/feuille-de-route.md)
- [Conventions](docs/conventions.md)

V1 : courant continu stationnaire. V2 : diodes et LED obligatoires. Ne constitue pas un outil de validation de sécurité réelle.

## Technologies retenues

Godot (édition .NET), C#, UnitsNet pour les grandeurs physiques, Math.NET Numerics pour le calcul numérique, NUnit pour les tests et NSubstitute pour les doublures de test. Godot 4.8 stable édition .NET et SDK .NET 10.0.116 installés ; compilation C# et versions NuGet à confirmer. Persistance JSON avec System.Text.Json.
