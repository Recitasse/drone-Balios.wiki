# Présentation du projet
## Contexte
Lors d'un projet collaboratif à l'université d'Orléans, différentes idées de projet furent émises, en l’occurrence un  projet portant sur l'observation des bîmes (des formations karstiques sous marines) avec un drone. Ce projet est parvenue à mes oreilles par une connaissance (celui qui avait proposé l'idée), cependant celui-ci (le projet) fut qualifié comme beaucoup trop ambitieux et complexe pour une UE (Unité d'Enseignement) de découverte. J'ai donc repris l'idée de faire un drone sous-marin, mais vu les limitations techniques (et de budgets) nous nous sommes rabattus sur l'idée d'un petit bateau autonome pour effectuer des relevés bathymétrique pour localiser ces bîmes.

## Objectif
### Pour quoi faire ?
L'objectif est de mesurer, relever les emplacements des bîmes le long de la Loire. Pour ce faire il nous faut réaliser des cartes topographiques du sol sous-marin.
![Bîme de la Loire](http://www.maxousoft.fr/wp-content/uploads/perte-jargeau.jpg)
Ces formations karstiques seront repérées par le drone par l'utilisation d'un SONAR et d'un module GPS pour les coordonnées.

### Résultats attendus
Soit sur une carte (générée aléatoirement) suivant le chemin (en noir):
![carte théorique](https://i.imgur.com/Te3BTmG.png)
On obtiendrait par exemple ces relevés bathymétriques suivant : 
![relevé bathymétrique](https://i.imgur.com/wKke2Ik.png)
La reconstruction donnerait donc :
![carte bathymétrique estimée](https://i.imgur.com/GZ5tkOS.png)
Soit la comparaison avec la carte théorique :
![comparaison entre les deux cartes](https://i.imgur.com/pzB98E7.png)

### Conception
Le drone est holonome (omnidirectionnel), bien que plus dur à réguler, nous avons opter pour une large palette de mouvement, d'une part pour l'expérience de pilotage et la commandabilité (plus de détail dans la partie simulation).

Le budget alloué est de 500€ maximum, la précision et l'opérabilité des capteurs sont donc limités. 

## La v.1.0
### Les fonctionnalités
Interface homme-machine : L'opérateur pourra choisir entre 2 modes de commande, le mode manuel, où l'utilisateur pilote le drone avec une contrôleur connecté à l'ordinateur. Et le mode automatique, où le drone planifiera sa trajectoire et évitera les obstacles pour effectuer les relevés.