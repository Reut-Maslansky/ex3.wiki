Interface: directed_weighted_graph



Class implementation: DWGraph_DS

  	This interface represents a directional weighted graph.

  	The interface has a road-system or communication network in mind- and supports a large number of nodes (over 100,000).

  	The implementation is based on an efficient compact representation.

List of functions:
node_data getNode(int key); returns the node_data by the node_id, null if none.

edge_data getEdge(int src, int dest); returns the data of the edge (src,dest), null if none.

void addNode(node_data n); adds a new node to the graph with the given node_data.

void connect (int src, int dest, double w); connects an edge with weight w, between node src to node dest.

Collection<node_data> getV();  returns a pointer for the collection representing all the nodes in the graph.

Collection<edge_data> getE(int node_id);  returns a pointer for the collection representing all the edges getting out of the given node

node_data removeNode(int key); deletes the node from the graph and removes all edges which starts or ends at this node. 

edge_data removeEdge(int src, int dest); deletes the edge from the graph.

int nodeSize(); returns the numbers of vertices in the graph.

int edgeSize(); returns the number of edges in the graph.

int getMC(); returns the Mode count – for testing changes in the graph.

Added functions in the class implementation and explanations:
Collection<edge_data> getEDest(int node_id); this method returns a pointer for the collection representing all the edges that are coming from the dest node.

node_data removeNode(int key); removes the node from the node graph’s list, also remove each edge that is connected to it.