# ADR 0001 — Fondations du simulateur électrique

Date : 18 décembre 2026  
Statut : accepté pour les choix explicitement validés ; détails d'implémentation à confirmer.

## Contexte
Jeu éducatif évolutif vers l'installation et la rénovation de logements. Priorité à la fidélité des lois physiques, avec un périmètre initial maîtrisable.

## Décisions
- Godot + C#, plutôt qu'un moteur Java séparé : homogénéité technologique.
- Français pour documentation et identifiants propres au projet.
- Séparation du domaine électrique et de la représentation graphique ; architecture hexagonale recommandée, découpage technique à confirmer.
- Courant continu stationnaire déterministe en V1, composants linéaires pour chaque état ; diodes et LED reportées obligatoirement en V2.
- Conducteurs et sources idéaux ou physiques simplifiés : préserver l'apprentissage et permettre des courants de court-circuit calculables lorsque le modèle le permet.
- Risques et dépassements signalés sans détérioration, sauf changement d'état normal des protections.
- Grille stricte et longueur physique indépendante du tracé ; jonctions explicites.
- Instruments intégrés au circuit, assistance indépendante, catalogue et personnalisation.
- Mise sous tension automatique ou manuelle.

## Alternatives écartées ou reportées
Java avec intégration Godot (complexité d'interopérabilité), placement libre, conducteurs exclusivement idéaux, détérioration immédiate, simulation temporelle et alternative dès la V1, solveur non linéaire dès la V1.

## Conséquences
Tests du domaine sans moteur graphique ; gestion explicite des résultats indéterminés et incompatibilités ; recalcul après déclenchement ; extension du solveur en V2 sans refonte de l'éditeur. Les modèles simplifiés ne valident pas la sécurité réelle. Voir [conception](../conception.md) pour les règles détaillées et propositions ouvertes.
