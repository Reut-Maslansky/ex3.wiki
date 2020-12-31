# class DiGraph(GraphInterface):

This class represents a directional weighted graph.

The class has a road-system or communication network in mind- and supports a large number of nodes (over 100,000). The implementation is based on an efficient compact representation. 

## **# List of functions:**

**get_node(self, id: int) -> Node:** returns the node_data by the node_id, null if none.

**add_node(self, node_id: int, pos: tuple = None) -> bool:** adds a new node to the graph with the given node_data.

**add_edge(self, id1: int, id2: int, weight: float) -> bool:** connects an edge with weight w, between node src to node dest.

**get_all_v(self) -> dict:** Return a dictionary of all the nodes in the Graph, each node is represented using apair  (key, node_data)
  
**all_in_edges_of_node(self, id1: int) -> dict:** Return a dictionary of all the nodes connected to (into) node_id ,each node is represented using a pair (key, weight).
    
**get_src(self, id1: int) -> dict:** Returns a node src list (Nodes he has an vector TO them)
   
**get_dest(self, id1: int) -> dict:** Returns a node dest list (Nodes he has an vector FROM them)

**all_out_edges_of_node(self, id1: int) -> dict:** Return a dictionary of all the nodes connected from node_id, each node is represented using a pair (key,weight).

**remove_node(self, node_id: int) -> bool:** deletes the node from the graph and removes all edges which starts or ends at this node. 

**remove_edge(self, node_id1: int, node_id2: int) -> bool:** deletes the edge from the graph.

**v_size(self) -> int:** returns the numbers of vertices in the graph.

**e_size(self) -> int:** returns the number of edges in the graph.

**get_mc(self) -> int:** returns the Mode count – for testing changes in the graph.