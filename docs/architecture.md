# Architecture

Godot avec C# est retenu. Architecture hexagonale : le domaine électrique ne dépend ni de Godot, ni de la persistance, ni des missions. Les frontières et noms ci-dessous sont une proposition de conception, pas du code existant.

```mermaid
flowchart TD
    I[Interface Godot] --> A[Application et cas d'utilisation]
    A --> D[Domaine électrique]
    A --> S[Modèle schématique]
    A --> M[Missions et assistance]
    A --> P[Ports de persistance]
    F[Adaptateur de stockage JSON] -. implémente .-> P
    F --> J[System.Text.Json]
    D --> R[Contrat de résolution]
    R -.-> L[Solveur linéaire V1]
    R -.-> N[Solveur adapté aux diodes V2]
```

Le solveur retourne les grandeurs déterminées, indéterminées et les erreurs. La construction des équations, la résolution numérique et les diagnostics sont séparés. Une analyse nodale modifiée est une piste à confirmer, notamment pour les contraintes idéales redondantes et les sous-circuits flottants. Ne pas confondre matrice singulière et circuit incompatible.

```mermaid
classDiagram
    class Circuit
    class Composant
    class Borne
    class Conducteur
    class ConducteurIdeal
    class ConducteurPhysique
    class Jonction
    class NoeudElectrique
    class Schema
    class PlacementComposant
    class TraceConducteur
    Circuit *-- Composant
    Circuit *-- Conducteur
    Circuit *-- Jonction
    Composant *-- Borne
    Conducteur <|-- ConducteurIdeal
    Conducteur <|-- ConducteurPhysique
    Circuit ..> NoeudElectrique : topologie dérivée
    Schema *-- PlacementComposant
    Schema *-- TraceConducteur
    PlacementComposant --> Composant
    TraceConducteur --> Conducteur
```

```mermaid
sequenceDiagram
    participant J as Joueur
    participant A as Application
    participant S as Solveur
    participant P as Protections
    participant D as Diagnostics
    J->>A: Modifier le circuit
    loop Tant que des protections changent d'état
        A->>S: Résoudre le circuit
        S-->>A: Résultats ou erreur
        A->>P: Évaluer les seuils déterminables
        P-->>A: Déclenchements et causes
    end
    A->>D: Analyser les résultats et événements
    A-->>J: Afficher selon assistance
```

Les erreurs de résolution interrompent la boucle avec diagnostic ; aucun déclenchement fondé sur une valeur inventée. Les protections ne se referment pas automatiquement. Les missions, si validées, utilisent les résultats sans modifier le solveur.

Structure validée : src/SimulateurElectrique.Domaine, src/SimulateurElectrique.Application, src/SimulateurElectrique.Infrastructure, src/SimulateurElectrique.Godot ; tests séparés pour Domaine, Application et Infrastructure. Le modèle schématique reste distinct du modèle électrique. Godot 4.8 stable .NET et SDK 10.0.116 sont retenus ; compilation C# et framework cible net10.0 vérifiés. Voir ADR 0003 à 0007.

## Dépendances validées

UnitsNet est utilisé directement dans le domaine pour les grandeurs physiques et conversions ; les invariants électriques restent propres au domaine. Math.NET Numerics est encapsulé dans un adaptateur derrière un port de résolution numérique. NUnit et NSubstitute sont réservés aux projets de tests. Les identifiants externes restent inchangés. Voir [ADR 0002](adr/0002-bibliotheques-csharp.md).

```mermaid
flowchart TD
    G[Interface Godot] --> A[Application]
    A --> D[Domaine électrique]
    D --> U[UnitsNet]
    I[Adaptateur numérique] --> D
    I --> N[Math.NET Numerics]
    G --> I
    G --> F[Adaptateur JSON]
    F --> A
    F --> J[System.Text.Json]
    T[Tests NUnit et NSubstitute] --> D
    T --> A
    T --> I
```

## Persistance

Le port de persistance appartient à l'application. L'adaptateur JSON utilise des DTO dédiés et un format versionné. Le modèle électrique et les données graphiques sont sauvegardés ; les résultats dérivés sont recalculés au chargement. Voir [ADR 0007](adr/0007-persistance-json.md).

Versions des packages : voir [ADR 0005](adr/0005-dependances-nuget.md).
