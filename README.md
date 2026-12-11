🛰️ Satellite Pointing Simulator

 Présentation

Simulateur interactif 3D permettant de visualiser les directions de pointage d'antennes vers un satellite en vérifiant la cohérence sur un globe et sur une terre plate.

L'application fonctionne directement dans un navigateur Web, sans installation ni connexion Internet obligatoire.

 Objectif

Comparer les directions de visée sur deux modèles géométriques :

Terre sphérique : représentation tridimensionnelle du globe.
Terre plate : représentation utilisant la projection azimutale équidistante de Gleason.

L'objectif est d'étudier la convergence des directions de pointage à partir de différentes positions géographiques.

 Fonctionnement

Le simulateur permet :

La saisie des coordonnées GPS des observateurs.
L'ajout et la suppression de stations.
La modification des azimuts et élévations.
Le positionnement d'un satellite géostationnaire au choix.
La modification du rayon terrestre.
La visualisation des vecteurs de pointage en 3D.
L'affichage des formules mathématiques et de leurs variables.
La comparaison des deux modèles géométriques.
L'importation et l'exportation des données au format JSON.
Représentation graphique

Quatre modes d'affichage sont disponibles :

Grille géographique.
Contours des continents.
Continents colorés.
Texture terrestre réaliste.
 
 Sources

Les données initiales proviennent de captures de calculateurs de pointage et de documents relatifs à la réception du satellite QO-100.

Les sources documentaires pourront être complétées et vérifiées indépendamment.

 Limites scientifiques

Les angles calculés par des logiciels de pointage doivent être distingués des mesures physiques réalisées sur les antennes.

La comparaison dépend des hypothèses géométriques retenues pour chaque modèle.

Le simulateur constitue un outil de visualisation et d'analyse géométrique. Il ne représente pas, à lui seul, une preuve expérimentale indépendante de la forme terrestre.


Technologies
HTML5
CSS3
JavaScript
Canvas 2D Transparence

Le code source est accessible afin de permettre la vérification des formules mathématiques et des méthodes de calcul.

Lancer le simulateur en ligne:
https://radiokitty.github.io/satellite-pointing-simulator/
