# class GraphAlgo(GraphAlgoInterface):

This class represents a Directed weighted graph theory algorithms including various functions to iterate through the graph,

check its connectivity, save and load a graph in Json format etc…

***

## **List of functions:**

**__init__(self, graph: DiGraph = None):** 
> initial the graph on which this set of algorithms operates on.

**get_graph(self) -> DiGraph:** 
> returns the underlying graph of which this class works.

**shortest_path(self, id1: int, id2: int) -> (float, list):** 
> returns the length of the shortest path between id1 to id2,
and also an ordered list of nodes. id1 🡪 n1 🡪 n2 🡪…🡪 id2.

> > This method based on Dijkstra Algorithm.
> > The data of this algorithm will save in a temporal Node, contains-
> >1. The shortest weight from the source vertex to this vertex.
> >2.The vertex neighbor that connect this vertex and update him this value of weight accepted.
> >  (By default the vertex tag contains INF and the vertex parent points as a vertex with key -1).
> >         
> > Returns Tuple contain:
> >1. The length of the shortest path between src to dest
> > If no such path, returns inf and an empty list
> >2. The shortest path between src to dest - as an ordered List of nodes: src--> n1-->n2-->...dest
> >   If no such path --> returns an empty List.
> >     
> > 
> > The function goes through all the neighbors of the source vertex and does them "weight relief" if necessary-
> > That is, if we have reached a vertex whose weight can be reduced relative to its current weight, we will update the information contained the temporal vertex.
> > The implementation of the algorithm is done by a priority queue, which is implementation by a function of comparing the weights (tag) of the temporal vertexes in the queue.

**bfs(self, id1: int, flag: int) -> list:** 
> > bfs will pass over the nodes that we can reach from the src node we will send to the function.
> >      
> > Return list of those nodes.
> >      
> > The function receives a vertex key from which we will perform the test on the graph connected test.
> > During the test we will mark the vertices in the graph in the "tag" that each vertex holds.

**connected_component(self, id1: int) -> list:** 
> Finds the Strongly Connected Component(SCC) that node id1 is a part of.
> > Return: The list of nodes in the SCC
> > 
> > This method is based on the BFS Algorithm- with little changes.
> > We will send the node we want find his SSC and do BFS algorithm that will return the list of nodes that we can reach from this node.
> > After this we will "reverse" the graph's edges and will send the node to BFS one more time.
> > Finally, we merge the lists and return the union.  

** connected_components(self) -> List[list]:** 
> Returns the Strongly Connected Component(SCC) in the graph, in a form of a list.

**save_to_json(self, file_name: str) -> bool:** 
> Saves this weighted directed graph to the given file name – in JSON format.

**load_from_json(self, file_name: str) -> bool:** 
> Loads a graph to this graph algorithm. 
> > If the file was successfully loaded – the underlying graph of this class will be changed. 
> > In case if was not loaded the graph should remain as is.

**plot_graph(self) -> None:** 
> Plots the graph.
> > If the nodes have a position, the nodes will be placed there.
> > Otherwise, they will be placed in a random but elegant manner.
<br />
<a href="https://ibb.co/PDQ3sxY"><img src="https://i.ibb.co/Vwmr0VN/plot.jpg" alt="plot" border="0"></a>
