1. **TileView
***
**: The values that are visible for a given tile.
2. **Tile**: Tile knows its position and if it has been shot before
3. **ShipName**: Name of all the ships in the game 
4. **Ship**: A Ship has all the details about itself. For example the ship name, size, number of hits taken and the   location. It's able to add tiles, remove, and hits taken and if it’s deployed and destroyed. 
5. **seaGridAdapter**: The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile. 
6. **SeaGrid**: The SeaGrid is the grid upon which the ships are deployed.
7. **Result of attack**: the result of an attack.
8. **Player**: Player has its own PlayerGrid, and can see an EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach. 
9. **ISeaGrid**:  The ISeaGrid defines the read-only interface of a Grid. This allows each player to see and attack their opponents grid. 
10. **Direction**:  The direction the ship can be oriented.
11. **BattleShipsGame**: The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players’ ships are all deployed before starting the game. It also allows players to shoot and swap turns between players. It will also check if players are destroyed.
12. **AttackResult**: ''' AttackResult gives the result after a shot has been made.
13. **AIPlayer**: The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles
14. **AIOption**: The different AI levels.
15. **AiMediumPlayer**: The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship
16. **AIHardPlayer**:  AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. If Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit
