# *Welcome to Pokemon's Path wiki!*
---------------------------------------------------------------------------------------------------------------------

----------------------------------------
# :open_file_folder: *api Package:*
----------------------------------------

## :large_blue_diamond: *Node Class:*
### This class represents the set of operations applicable on a node (vertex) in a directed weighted graph.
Function: | Description:
------------------|---------------------
getKey() | Returns the unique key (ID) of a vertex
getLocation() | Returns the location of a vertex
setLocation() | Allows changing the vertex's location
getWeight() | Returns the weight associated with a vertex
setWeight() | Allows changing the vertex's weight
getInfo() | Returns the information associated with the vertex
setInfo() | Allows changing the information associated with the vertex
getTag() | Returns the "tag" data of the vertex
toString() | Returns the vertex as a String
equals() | Checks if two vertices are equals

---------------------------------------
## :large_blue_diamond: *Edge Class:*
### This class represents the set of operations applicable on a directional edge in a directed weighted graph.
Function: | Description:
------------------|---------------------
getSrc() | Returns the unique key of the source vertex of the edge
getDest() | Returns the unique key of the destination vertex of the edge
getWeight() | Returns the weight of the edge
getInfo() | Returns the information associated with this edge
setInfo() | Allows changing the information associated with this edge
getTag() | Returns the "tag" data of the edge
setTag() | Allows setting the "tag" value for an edge
toString() | Returns the edge as a String
equals() | Checks if two edges are equal

---------------------------------------
## :large_blue_diamond: *Location:*
### This class represents a geo location (x,y,z), aka extends Point3D from util.
Function: | Description:
------------------|---------------------
Location() | Returns the location of the vertex. 

---------------------------------------
## :large_blue_diamond: *DWGraph_DS Class:*
### This class represents a directional weighted graph.
Function: | Description:
------------------|---------------------
getNode() | Returns the vertex by a unique key (ID)
getEdge() | Returns the data of the edge
addNode() | Adds a new vertex to the graph
connect() | Connects an edge with weight between two vertices
getV() | Returns a shallow copy of the collection representing all the vertices in the graph
getE() | Returns a shallow copy of the collection representing all the edges connected to a given vertex
removeNode() | Deletes a vertex from the graph and removes all the edges connected to this vertex
removeEdge() | Deletes the edge from the graph
nodeSize() | Returns the number of vertices in the graph
edgeSize() | Returns the number of edges in the graph
getMC() | Returns the Mode Count which represents the amount of changes made to the graph
toString() | Returns the graph as a String
reverseString() | Returns the graph as a reversed String
equals() | Checks if two graphs are equal
reverse() | Returns a deep copy of the reversed graph

---------------------------------------
## :large_blue_diamond: *DWGraph_Algo Class:*
### This class represents a Directed Weighted Graph Theory Algorithms.
Function: | Description:
------------------|---------------------
init() | Initializes the graph
getGraph() | Return the underlying graph
copy() | Computes a deep copy of this weighted graph
isConnected() | Returns true iff there's a valid path from each vertex to each other vertex
shortestPathDist() | returns the length of the shortest path between two vertices
shortestPath() | Returns the shortest path between two vertices as an ordered list of nodes
save() | Saves a weighted directed graph to a given file name
load() | Loads a graph to this graph algorithm
readFromJson() | Reads the graph from Json
toString() | Returns the graph's algorithm as a String
equals() | Using equals method of the basic graph

---------------------------------------
>  ## :large_blue_diamond: *Node_Algo Inner Class:*
>> ### A private inner class extending Node class with additional methods of a vertex.
>>>

 Function: | Description:
------------------|---------------------
compareTo() | Compares between two vertices
getPrice() | Returns the price
setPrice() | Sets the price
getPrev() | Returns the previous vertex
setPrev() | Sets the previous vertex

----------------------------------------
# :open_file_folder: *gameClient Package:*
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
size() | Returns the amount of Pokemons in the game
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
