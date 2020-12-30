#  Class implementation: DWGraph_Algo

This interface represents a Directed weighted graph theory algorithms including various functions to iterate through the graph,

check its connectivity, save and load a graph in Json format etc.…

<a href="https://imgbb.com/"><img src="https://i.ibb.co/yW4bNfk/Webp-net-resizeimage.jpg" alt="Webp-net-resizeimage" border="0"></a>

***
## **List of functions:**

**Init(directed_weighted_graph);** initial the graph on which this set of algorithms operates on.

**getGraph();** returns the underlying graph of which this class works.

**shortestPath(int src, int dest);** returns the length of the shortest path between src to dest.
and also an ordered list of nodes. Src 🡪 n1 🡪 n2 🡪…🡪dest.

**connectedComponents();** Returns the Strongly Connected Component(SCC) in the graph, in a form of a list.

**save(String file);** saves this weighted directed graph to the given file name – in JSON format.

**load(String file);** loads a graph to this graph algorithm. If the file was successfully loaded – the underlying graph of this class will be changed. In case it was not loaded the graph should remain as is.
***
### Added functions in the class implementation and explanations:
>**bfs(int key, int flag);** 

The function receives a vertex key from which we will perform the test on the graph connected test. During the test we will mark the vertices in the graph in the "info" that each vertex holds.

 At the end we will return the number of times we changed the vertex info, and thus we will know if during the iterations we went over the amount of vertices that exist in the graph.

 In this operation, of comparing the counter with the number of vertices in the graph-

 we saved another pass over all the vertices in the graph- in a loop of o(v) where v is the number of vertices in the graph.

>**Dijkstra’s(int src, int dest);**

This algorithm based on Dijkstra Algorithm. The data of this algorithm will save in a temporal Node-

**1. tag**- The shortest weight from the source vertex to this vertex.

**2.Neighbor**- The vertex neighbor that connect this vertex and update him this value of weight accepted.

(By default the vertex tag contains Max_Value_Int and the vertex parent points as a vertex with key -1).

The function goes through all the neighbors of the source vertex and does them "weight relief" if necessary-

that is, if we have reached a vertex whose weight can be reduced relative to its current weight, we will update the information contained the temporal vertex.

The implementation of the algorithm is done by a priority queue, which is implementation by a function of comparing the weights (tag) of the temporal vertexes in the queue.
