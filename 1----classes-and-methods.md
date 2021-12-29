


![](https://github.com/HarelGiladi/Ex3/blob/main/graphs_png/Ex3UML.png)
## GLocation:

this class represents a  three-D location by:
 
x,y,z(in our case the z is 0) - float numbers on the space

**methods:**

   *distance from another instance of this class
 

## Node:

this class represents a node in a directed weighted graph by:

    info - color 

    tag - help for algorithm

    Glocation - the node location

    key - the id of the node 

    weight - the weight of a node(in our case 0)

## Edge:

this class represents an edge between two nodes by:
     
    src - the start node id

    dst - the end node id
 
    weight - the weight of the edge(the cost to use it)

    info - color

    tag - for help

## DiGraph:

This class represents a directional weighted graph by:
     
     nodes - a dictionary of the graph nodes (node id: node data)

     edges - a dictionary of dictionary for all the edges that goes out from each node

     SizeOfEdge - the number of edges

     MC - the number of actions performed on this graph

**methods:**

      v_size - returns the num of nodes

      e_size - returns the num of edges

      get_all_v - returns a dictionary of all the nodes

      all_in_edges_of_node - returns a dictionary of all the edges that goes into the given node      
 
      get_mc - returns the mc

      add_edge - adds an edge to the graph

      add_node - adds anode to the graph

      get_node - returns an specific node(just for comfort)

      remove_node - remove a specifIc given node

      remove_edge - remove a specifIc given edge
      

## GraphAlgo:

This class represents algorithms on a directed weighted graph by:

     graph - an DiGraph

**methods:**

     load_from_json - loads a graph from a json file

     save_to_json - saves the graph in a form of a json file

     shoertest_path - returns the path(list of nodes), and the diss it took

     tsp - returns the path(list of nodes), and the diss it took

     center - returns the center node of the graph and the min-max distance

     plot - draws the graph
     
     

Algorithms links:


      see: https://en.wikipedia.org/wiki/Shortest_path_problem

      shortestPathDist --> Computes the the shortest path between src to dest

      see: https://en.wikipedia.org/wiki/Shortest_path_problem

     shortestPath --> Computes the the shortest path between src to dest - and returns ordered 
     List of nodes: src--> n1-->n2-->...dest

     see: https://en.wikipedia.org/wiki/Shortest_path_problem

     center --> Finds the NodeData which minimizes the max distance to all the other nodes.

     see: https://en.wikipedia.org/wiki/Graph_center

     tsp --> Computes a list of consecutive nodes which go over all the nodes in cities. the sum 
     of the weights is the "cost" of the solution - the lower the better.

    see: https://en.wikipedia.org/wiki/Travelling_salesman_problem






