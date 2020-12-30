# **Class implementation: DiGraph**
This interface represents a directional weighted graph.

The interface has a road-system or communication network in mind- and supports a large number of nodes (over 100,000).

The implementation is based on an efficient compact representation.

## **# List of functions:**

**getNode(int key);** returns the node_data by the node_id, null if none.

**addNode(node_data n);** adds a new node to the graph with the given node_data.

**add_edge (int src, int dest, double w);** connects an edge with weight w, between node src to node dest.

**getV;** returns a pointer for the collection representing all the nodes in the graph.

**getE;** returns a pointer for the collection representing all the edges getting out of the given node

**remove_node(int key);** deletes the node from the graph and removes all edges which starts or ends at this node. 

**remove_edge(int src, int dest);** deletes the edge from the graph.

**v_size();** returns the numbers of vertices in the graph.

**e_size();** returns the number of edges in the graph.

**get_MC;** returns the Mode count – for testing changes in the graph.