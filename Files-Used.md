TileView:  The values that are visible for a given tile.
Tile: Tile knows its position and if it has been shot before
ShipName: name of all the ships in the game 
Ship: A Ship has all the details about itself. For example the ship name, size, number of hits taken and the location. It's able to add tiles, remove, hits taken and if its deployed and destroyed. 

seaGridAdapter: The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile. 

SeaGrid: The SeaGrid is the grid upon which the ships are deployed.

**Result of attack**
**Player**: Player has its own PlayerGrid, and can see an EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach. 

**ISeaGrid**
**Direction** : ''' The direction the ship can be oriented.

**BattleShipsGame** : The BattleShipsGame controls a big part of the game. It will add the two players to the game and    
make sure that both players ships are all deployed before starting the game.It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

**AttackResult**: Result of an attack
**AIPlayer** : 
**AIOption** : The different AI levels.

**AiMediumPlayer** : The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship
**AIHardPlayer** : 
