
# Description
Ce projet est un mini jeu Space Invaders développé dans le cadre du module
Design Patterns.  
L’objectif principal du projet est de démontrer l’utilisation correcte et
pertinente de plusieurs patrons de conception dans une architecture orientée objet.

Le gameplay est volontairement simple afin de mettre l’accent sur la conception
logicielle plutôt que sur la complexité du jeu.

#Design Patterns Implémentés

 1. State Pattern
Utilisé pour gérer les différents états du jeu :
- Menu
- Playing
- Game Over  

Il est également utilisé pour gérer les états du joueur.

 2. Decorator Pattern
Utilisé pour ajouter dynamiquement des capacités au joueur :
- Augmentation de la vitesse (SpeedBoost)
- Power-ups temporaires

 3. Composite Pattern
Utilisé pour représenter la structure hiérarchique du jeu :
- Un niveau contient plusieurs entités (ennemis, groupes, etc.)
- Permet de manipuler un ensemble d’objets de manière uniforme

 4. Factory Pattern
Utilisé pour centraliser la création des ennemis.
Cela permet de découpler la logique de création du reste du jeu.

 5. Singleton Pattern
Utilisé pour :
- GameManager (gestion globale du jeu)
- GameLogger (système de logging)

# Architecture du Projet
Le projet est organisé de manière modulaire afin de faciliter la maintenance
et l’extension du code.  
Chaque design pattern est clairement identifiable dans le code source.



# Technologies Utilisées
- Langage : Java
- Environnement : VS Code
- JDK : Java 8 ou supérieur
- Logging : système personnalisé
- UML : PlantUML


