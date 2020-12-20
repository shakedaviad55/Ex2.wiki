----------------------------------------
# :open_file_folder: *api Package:*
*This package represents the server-side's algorithms and data structures.*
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
connect() | Connects an edge with a weight between two vertices
getV() | Returns a shallow copy of the collection representing all the vertices in the graph
getE() | Returns a shallow copy of the collection representing all the edges connected to a given vertex
removeNode() | Deletes a vertex from the graph and removes all the edges connected to this vertex
removeEdge() | Deletes the edge from the graph
nodeSize() | Returns the number of vertices in the graph
edgeSize() | Returns the number of edges in the graph
getMC() | Returns the Mode Count which represents the number of changes made to the graph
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