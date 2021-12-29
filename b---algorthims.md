## shortest path:

    This algorithm gets a source and a destination and returns the short way between them.
    The algorithm does this while going through all the vertices as long as we have not visited them
    and the edges associated with each vertex.
    for each vertex we initialized its weight to be the shortest way to reach
    it from the src and the tag to be from whom we reached it
    when we finished with a vertex we painted it black.
    we implemented the algo we learned at algorithms course
    @param src
    @param dest
    @return the shortest path from src to dest

## center:
    Finds the node that has the shortest distance to it's farthest node.
    return: The nodes id, min-maximum distance
    This function uses a Dijkstra-algorithm.
    We will run with a vertex that does not exist.
    the algorithm initializes all the vertices' weights to the shortest way to them from the source
    we find the longest way to a target vertex out of the shortest.
    from all the longest paths find the minimum out of it and that will be the center.

## TSP:
    Finds the shortest path that visits all the nodes in the list
    :param node_lst: A list of nodes id's
    :return: A list of the node's id's in the path and the overall distance
    This function uses shortestPathDist & shortestPath
    The function runs from the first vertex on the list and examines the shortest path to the 
    rest of the vertices.
    we calculate the path from the first to the vertex we reached in the shortest
    the path from the first.
    then we continue with that vertex and so on.
    in each level, we Add the path to the ans_list.

## BFS:
     A Breadth-first search  - return true iff 
     we can have a path from the given node to all the other nodes in the given graph




## Is_Connected:

    We will use bfs algorithm which checks if it is possible to reach from any 
    vertex to any vertex.
    for a specific vertex if the whole graph is painted black and so is the converse
    graph with the same vertex
    then the graph is connected
    return true if and only if (iff) there is a valid path from each node to each 



## dijkstra:
    This algorithm gets a source and a destination and returns the short way between them.
    The algorithm does this while going through all the vertices as long as we 
    have not visited them
    and the edges associated with each vertex.
    for each vertex we initialized its weight to be the shortest way to reach it from the src
    and the tag to be from whom we reached it
    when we finished with a vertex we painted it black.
    we implemented the algo we learned at algorithms course
    @param src
    @param dest
    @return the shortest path from src to dest

