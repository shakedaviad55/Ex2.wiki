----------------------------------------
# :open_file_folder: *gameClient Package:*
*This package represents the client-side's visualization (GUI), algorithms and data structures of the game.*
----------------------------------------
## :large_blue_diamond: *Agent Class:*
### This class represents an Agent in the game.
Function: | Description:
------------------|---------------------
update() | Updates the game's Agent
getId() | Gets the agent's ID
getNode() | Gets the agent's vertex
getSrc() | Gets the agent's source
getDest() | Gets the agent's destination
getSpeed() | Gets the agent's speed
getPos() | Gets the agent's position
getEdge() | Gets the agent's edge
toString() | Returns the agent as a String

---------------------------------------
## :large_blue_diamond: *Agents Class:*
### Represents the list of the game's Agents.
Function: | Description:
------------------|---------------------
update() | Updates the agents
size() | Returns the amount of agents in the game
iterator() | Returns an iterator of agents
getAgent() | Returns an agent by a unique key
DPS() | Returns the minimal distance between two vertices
getSpeed() | Gets the agent's speed
toString() | Returns the agents as a String
getEdge() | Gets the agent's edge
toString() | Returns the agent as a String

---------------------------------------
## :large_blue_diamond: *Pokemon Class:*
### Represents the Pokemons in the Game.
Function: | Description:
------------------|---------------------
update() | Updates the game's Pokemon
simplifyPos() | Simplifies the position of the Pokemon
getValue() | Gets the Pokemon's value
getType() | Gets the Pokemon's type
getLocation() | Gets the Pokemon's location
setEdge() | Adds an edge on which the Pokemon is located on
getEdge() | Gets the edge on which the Pokemon is located on
toString() | Returns the Pokemon as a String
compareTo() | Compares between two Pokemon values

---------------------------------------
## :large_blue_diamond: *Pokemons Class:*
### Represents the list of Pokemons in the game.
Function: | Description:
------------------|---------------------
update() | Updates the Pokemons of the game
size() | Returns the number of Pokemons in the game
iterator() | Returns an iterator of Pokemons
toString() | Returns the list of Pokemons as a String

---------------------------------------
## :large_blue_diamond: *Information Class:*
### Represents the game's information.
Function: | Description:
------------------|---------------------
update() | Updates the game's information
setGameLevel() | Sets the game's level
getGameLevel() | Gets the game's level
getGrade() | Gets the grade
setGrade() | Sets the grade
getMoves() | Gets the moves
setMoves() | Sets the moves
getPokemons() | Gets the Pokemons
setPokemons() | Sets the Pokemons
getAgents() | Gets the Agents
setAgents() | Sets the Agents
getGraph() | Gets the graph as a String
setGraph() | Sets the graph as a String

---------------------------------------
## :large_blue_diamond: *GameAlgo Class:*
### Represents the game's algorithms.
Function: | Description:
------------------|---------------------
update() | Updates the game's information
sendAgentsToPokemons() | Sends the agents to the pokemons on the graph, updates the Pokemon list and handlingPokemons list
moveAgents() | Moves the agents on the graph and updates the agents
getGraph() | Gets a directed weighted graph
startGame() | Starts the game
getGame() | Returns the game server
getPokemons() | Returns the game's Pokemons
getAgents() | Returns the game's agents
getInfo() | Returns the game's information
isRunning() | Checks if the game is currently running
averageTime() | Calculates the average time the game is "allowed" to sleep

---------------------------------------