# Conception fonctionnelle et physique

## Vision
Jeu éducatif de construction de schémas, expérimentation, puis installation et rénovation virtuelle de maisons et appartements. Les lois physiques priment sur les règles de jeu.

## Simulation V1 — validé
Courant continu stationnaire, déterministe, lois d'Ohm et de Kirchhoff, puissance et effet Joule. Topologies arbitraires, recalcul lors des modifications électriques ou changements d'état sous tension. Pas de temps, température, vieillissement ni détérioration effective, sauf fonctionnement normal des protections. Les limites nominales et maximales sont distinctes ; les dépassements produisent des avertissements et risques, sans interrompre arbitrairement la simulation. Une incompatibilité physique est une erreur, pas une valeur inventée. Les courants ou tensions indéterminés sont signalés comme tels.

## Catalogue — principe validé
Références prédéfinies et composants personnalisables. Caractéristiques physiques et limites configurables selon le type. Proposition à confirmer : définitions immuables, duplication, versions personnalisées réutilisables, instances identifiées séparément, aucune modification rétroactive ; stock, prix, fabricant et disponibilité indépendants du modèle physique.

## Schémas — validé
Grille stricte extensible, zoom, déplacement de caméra, rotation par 90°, fils horizontaux/verticaux à plusieurs coudes, symboles conventionnels. Jonctions explicites ; croisement sans connexion automatique ; transformation explicite d'un croisement en jonction et inversement. Un coude est graphique uniquement. Déplacement et rotation conservent les connexions ; suppression d'un composant supprime ses connexions ; suppression d'un fil supprime sa connexion ; suppression d'une jonction de croisement sépare les fils. Pas de superposition de composants. Bornes et fils non raccordés autorisés. Modèle schématique indépendant du modèle électrique.

## Alimentation — validé
Modes automatique et manuel ; mise sous tension explicite en mode manuel, recalcul lors des modifications sous tension. Mise hors tension globale et activation/désactivation individuelle des générateurs indépendantes des interrupteurs. Édition sous tension autorisée en atelier virtuel, interdite en mode réaliste. Manipulation des commandes hors tension autorisée. La sémantique électrique précise d'un générateur désactivé reste à définir.

## Conducteurs — validé
Idéal : résistance nulle, aucune longueur requise ; courant parfois indéterminé dans les boucles idéales. Physique : longueur strictement positive saisie manuellement, section positive, matériau, R = rho × L / S à résistivité constante. Courant maximal facultatif, chute de tension et pertes calculées. Annotations facultatives (identifiant, longueur, section, matériau). Tracé graphique indépendant de la longueur physique ; modifier celle-ci déclenche un recalcul, déplacer un coude non. Dans un bâtiment futur, longueur calculée à partir du cheminement réel à l'échelle, y compris vertical.

## Générateurs — validé
Idéal : tension constante, résistance interne nulle. Physique : force électromotrice E et résistance interne positive constante r ; U = E - rI en convention générateur. Court-circuit physique simplifié : Icc = E/r. Court-circuit d'une source idéale non nulle : contraintes incompatibles. Nombre de sources non limité par les règles métier ; polarités, associations série/parallèle et opposition prises en compte. Sources idéales de tensions incompatibles en parallèle : erreur ; sources idéales identiques : répartition individuelle éventuellement indéterminée. Sources physiques différentes : courants de circulation possibles. Détection des courants de recharge non autorisés et des limites d'intensité. Pas de capacité, décharge, vieillissement, température ou limitation active de courant.

## Récepteurs — validé
- Résistance fixe strictement positive.
- Rhéostat : plage configurable, minimum éventuellement nul, réglable sous tension.
- Lampe à incandescence simplifiée : R = Unom²/Pnom, valeurs nominales positives, résistance constante ; luminosité indicative min(1, P/Pnom). Pas de variation thermique du filament.
- Limites de tension, puissance et éventuellement courant configurables. Dissipation calculée sans échauffement simulé.

## Commandes — validé
Interrupteur simple à deux bornes, bouton-poussoir normalement ouvert, bouton-poussoir normalement fermé, commutateur à trois bornes (va-et-vient). Contacts fermés idéaux, ouverts sans courant. Limites de tension et courant configurables. Boutons revenant à leur état de repos au relâchement ; interrupteurs et commutateurs conservant leur position. Recalcul après changement d'état sous tension. Aucun rebond, arc ou temps de commutation.

## Protections — validé
Fusible intact/fondu, remplacement après fusion ; disjoncteur ouvert/fermé/déclenché, réarmement manuel. Seuil de surintensité instantané idéalisé, sans courbe temporelle. Ouverture effective puis nouvelle résolution ; historique des causes et grandeurs avant déclenchement. Ne pas inventer un courant pour déclencher une protection dans un circuit incompatible. Politique de déclenchements simultanés et traitement des courants indéterminés à préciser. Différentiels, terre, protections thermiques et surtensions reportés.

## Instruments — validé
Voltmètre à résistance interne élevée ; ampèremètre à résistance faible, éventuellement fusible interne ; ohmmètre à source interne et résistance connue, mesure hors tension uniquement, mesure invalide et risque signalé si circuit alimenté ; multimètre selon mode. Les instruments influencent réellement le circuit. Calibres manuels et automatiques, résolution d'affichage, OL hors calibre distinct du dépassement de limite admissible. Mauvais branchements autorisés virtuellement, diagnostics sans détérioration hors fusible. Pas de bruit ni incertitude aléatoire en V1. Mesure de continuité et résistance équivalente passive. Détails de commutation des bornes et excitation de mesure à préciser.

## Assistance — principe validé
Plusieurs niveaux indépendants du solveur. Proposition de profils à confirmer : apprentissage (valeurs, sens, explications et suggestions), intermédiaire (informations partielles), avancé (alertes générales), réaliste (instruments, pas de valeurs automatiques). Réglages personnalisables en atelier ; restrictions par mission proposées.

## Modes de jeu — proposition non encore validée
Atelier libre (prioritaire), apprentissage guidé, défis de conception, diagnostic et dépannage. Validation par critères physiques et fonctionnels, pas par comparaison à un schéma unique ; tester plusieurs états de commande, tolérances numériques, contraintes de matériel et sécurité. Enregistrement et reprise des circuits proposés.

## V2 et suite
Diodes et LED obligatoires dès la version suivante ; modèle linéaire par morceaux ou exponentiel à décider. Polarité, conduction automatique, limites directes/inverses et luminosité indicative à étudier. Potentiomètre, relais, moteurs, condensateurs, bobines, transformateurs et transistors ultérieurs sans version imposée. Courant alternatif, phénomènes temporels, installation et rénovation à long terme. Aucun usage de validation de sécurité réelle.
