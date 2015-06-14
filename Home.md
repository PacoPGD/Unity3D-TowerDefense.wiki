# Unity3D-TowerDefense

If you want to make a pull request you can if you indicate clearly that changes or improvements you have made .

Controls:
1-2: Select active tower.
LeftClick: Create tower.
RightClick: Rotate camera.
ScrollWheel: Zoom camera.
If mouse is in border of screen the camera move.

Game parameters editables in Unity:
Main camera have 2 scripts:
* Camera Movement: Move Speed, Zoom Speed, Rot Speed and Natural motion
* Grid: XSize "squares in x dimension", ZSize, Crystals, enemy time generate and Square "Square gameObject"

Prefabs:
* Square: The square need receive the other object to generate
* Crystal: The crystal script finish the game if a enemy touch the crystal
* Enemies: Velocity, Max Life, LifePortionObject and LifeBarSize
* Turret: Projectile and ReloadTime "The red turret haven´t reload time"

The enemies find the crystal using the Breadth-First Search algorithm "routeCalculation function" in this algorithm the enemy save the actual position in the board in a father node, all the distances between this node and the rest are infinite, the node checked nodes around and if the new distance is minor this node enters a queue and the father of this node is the checking node. The nodes of the queue repeat this method until it finds the destination node.


I create two diferent scripts for the tower because the blue cannon turret need create and shoot projectiles and the red laser turret need create a single projectile and move according to the needs. The enemys use a single script because the only differences are the speed and life but if new behaviors are added in the future we should study how to organize these script in an optimum way.

Assets Directory tree:
* Materials: With the materials of models
* Models: This directory contain the models of the game
* Prefabs: Contain the prefabs of game, have subdirectorys for Enemies, projectiles and turrets.
* Scripts: Contain the scripts of game, haven´t subdirectories because we have few files but in the future we can add the directories for better organization.
* Shaders: Include the shaders of game

Assets Links
* Turret: https://www.assetstore.unity3d.com/en/#!/content/13295

* Crystal: http://tf3dm.com/3d-model/crystal-72166.html

* enemies: https://www.assetstore.unity3d.com/en/#!/content/15159


VIDEO DEMOSTRATION: http://youtu.be/y1bVQoNbaZQ