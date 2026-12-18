# Feuille de route

Ordre proposé, sans échéances imposées. Aucun jalon logiciel n'est déclaré terminé.

## V1 — courant continu stationnaire
- [x] Choisir Godot + C# et consigner les décisions.
- [x] Choisir Math.NET Numerics, UnitsNet, NUnit et NSubstitute ([ADR 0002](adr/0002-bibliotheques-csharp.md)).
- [x] Installer Godot 4.8 stable .NET et vérifier le SDK .NET 10.0.116.
- [x] Valider organisation, TDD, configuration NuGet/SDK, persistance JSON et branches (ADR 0003 à 0008).
- [x] Vérifier la compilation C# Godot et le framework cible net10.0.
- [x] Sélectionner les versions stables NuGet selon les frameworks déclarés.
- [ ] Vérifier la restauration et l'exécution des tests avec les packages sélectionnés.
- [ ] Créer la branche implementation et les fichiers de configuration communs.
- [ ] Initialiser solution C#, projet Godot .NET, bibliothèques et tests.
- [ ] Intégrer UnitsNet, développer les invariants physiques, bornes, composants, catalogue et invariants.
- [ ] Construire topologie, jonctions, fils idéaux/physiques, sources et résistances.
- [ ] Intégrer Math.NET Numerics derrière le port de résolution et résoudre les circuits linéaires : série, parallèle, mailles, sources multiples, circuits flottants, contraintes incompatibles et courants indéterminés.
- [ ] Ajouter commandes, rhéostat, lampe, diagnostics et limites.
- [ ] Ajouter fusibles et disjoncteurs, historique et recalcul.
- [ ] Ajouter instruments, calibres et mesures invalides.
- [ ] Construire éditeur Godot sur grille, annotations, alimentation et assistance.
- [ ] Tester atelier libre et sauvegarde/chargement JSON versionné ; confirmer les modes de jeu avant implémentation.
- [ ] Si validés : apprentissage guidé, défis et dépannage, validation multi-états.
- [ ] Recette V1 : tests physiques, fonctionnels et graphiques, documentation des approximations.

## V2 — obligatoire
- [ ] Choisir modèle de diode (par morceaux ou exponentiel).
- [ ] Étendre solveur, gérer convergence et échecs.
- [ ] Implémenter diodes et LED, polarité, limites et luminosité.
- [ ] Tests de non-régression V1 et exercices adaptés.

## Versions ultérieures — ordre à définir
Potentiomètres, relais, moteurs et autres composants ; régime transitoire et alternatif ; protections différentielles et terre ; représentation physique des bâtiments, cheminements à l'échelle, stock, budget, installation et rénovation. Détérioration et thermique à réévaluer.
