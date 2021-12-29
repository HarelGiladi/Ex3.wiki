## shortest path:

      Computes the shortest path between src to dest - is an ordered list of nodes
      This function uses  Dijkstra Algorithm.
      The algorithm initializes each vertex from whom it came and then we extract while running back
      all the ancestors of the vertices
      then return the list in the correct order
     
     * @param src  - start node
     * @param dest - end (target) node
     * @return list of all the nodes in the path

## center:
      This function uses a Dijkstra algorithm.
      We will run with a vertex that does not exist.
      the algorithm initializes all the vertices' weights to the shortest way to them from the source.
      we find the longest way to a target vertex out of the shortest.
      from all the longest paths find the minimum out of it and that will be the center.
     
     * @return the Node data to which the max shortest path to all the other nodes is minimized.

## TSP:
      This function uses shortestPathDist & shortest-path
      The function runs from the first vertex on the list and examines the shortest path to the rest of the vertices.
      we calculate the list_path from the first to the vertex we reached in the shortest path from the first.
      then we continue with that vertex and so on.
      in each level, we Add the path to the al_list.
     
     * @param cities
     * @return a list of consecutive nodes which go over all the nodes in cities.
     



    