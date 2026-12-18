# Conventions de développement

Le français est obligatoire pour les classes, méthodes, propriétés, variables, espaces de noms, tests, documentation, commentaires, textes d'interface et messages de commit propres au projet. Les identifiants imposés par C#, .NET, Godot et les bibliothèques externes restent inchangés (ex. _Ready, _Process). Les noms de fichiers imposés comme README.md et project.godot sont conservés.

Proposition de style : PascalCase pour types et membres publics, camelCase pour paramètres et variables locales, identifiants sans accents pour faciliter l'interopérabilité ; prose française accentuée. Exemples : Circuit, ConducteurPhysique, CalculerResistance(), MettreSousTension(), DoitCalculerLeCourantEnSerie().

Développement piloté par les tests (TDD) recommandé : rouge, vert, refactorisation. Tests déterministes, tolérances numériques explicites, cas nominaux et limites, conservation des lois de Kirchhoff, distinction erreurs/indéterminations. Le domaine ne dépend pas de Godot. Les choix non validés sont documentés comme propositions ; toute évolution majeure fait l'objet d'un ADR. Les valeurs illustratives ne sont pas des prescriptions de sécurité.
