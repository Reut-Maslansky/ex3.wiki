# Java - Python - NetworkX Comparisons
### This page presents results of test comparisons of 3 methods implemented by us (in Java and Python) and Networkx library.
***
### There is 3 functions that will be compared:
* ***Shortest_path()*** - returns the length of the shortest path between id1 to id2, and also an ordered list of nodes. id1 🡪 n1 🡪 n2 🡪…🡪 id2.</br >
* ***connected_component(node_id)*** - Finds the Strongly Connected Component(SCC) that node id is a part of and return the list of nodes in the SCC.</br >
* ***connected_components()*** - Returns the Strongly Connected Component(SCC) in the graph, in a form of a list.</br >

***
***note***: When running Shortest_Path algorithm we execute it on 50 different nodes.
***


### **Computer Specs:**
* **Model:** ASUS UX461UN
* **RAM Memory:** RAM 16GB
* **Operation system:** Microsoft Windows 10 HOME
* **Processor:** Intel(R) Core(TM) i7-8550U @ 1.80GHz, 1992 Mhz, 4 Core(s)
***


### **Working environment:**
To compare fairly between the graphs, we generated 5 different weighted directed graphs in Java eclipse and saved them in a JSON formatted file.</br >
Using our written JSON load function we initialized our graph to be the same one in each environment.</br >

These graphs are **different** from the graphs we have been asked to check but indeed match the first requirement.</br >

10^6, 10^4, 10^4, 10^2 nodes, with randomly connected edges between each node.</br >

***

### Java:
| | V:100 , E:25 | V:1,000 , E:250 | V:10,000 , E:5000 | V:100,000 , E:2,000 | V:1,000,000 , E: 1,000 |
| --- | --- | --- | --- | --- | --- |
| ***load the file*** | 0.09s | 0.136s | 0.203s | 0.33s | 2.668s |
| ***Shortest_path()*** | 0.011s | 0.031s | 0.185s | 1.375s | 31.128s |
| ***connected_component(node_id)*** | 0.033s | 0.114s | 0.63s | 0.24s | 37.986s |
| ***connected_components()*** | 0.021s | 0.297s | 6.688s | 31.72s | 50.456s |

***

### Python:
| | V:100 , E:25 | V:1,000 , E:250 | V:10,000 , E:5000 | V:100,000 , E:2,000 | V:1,000,000 , E: 1,000 |
| --- | --- | --- | --- | --- | --- |
| ***load the file*** | 0.0009s | 0.0049 | 0.0712s | 0.3700s | 6.076s |
| ***Shortest_path()*** | 0.0s | 0.0056 | 0.787s | 8.08s | 17.543s |
| ***connected_component(node_id)*** | 0.0313s | 0.1962s | 0.572s | 0.6599s | 0.78s |
| ***connected_components()*** | 0.0s | 0.002s | 0.083s | 0.88s | 3.251s |

***
### networkx:
| | V:100 , E:25 | V:1,000 , E:250 | V:10,000 , E:5000 | V:100,000 , E:2,000 | V:1,000,000 , E: 1,000 |
| --- | --- | --- | --- | --- | --- |
| ***load the file*** | 0.0s | 0.0s | 0.019s | 0.178s | 2.808s |
| ***Shortest_path()*** | 0.013s | 0.004s | 0.008s | 0.002s | 0.0s |
| ***connected_components()*** | 0.0s | 0.0s | 0.0s | 0.369s | 4.9685s |

***
<a href="https://ibb.co/JKkzQBX"><img src="https://i.ibb.co/Qfm6dbs/cc.jpg" alt="cc" border="0"></a>
***
<a href="https://ibb.co/thrVP6r"><img src="https://i.ibb.co/N3BcnqB/ccs.jpg" alt="ccs" border="0"></a>
***
<a href="https://ibb.co/1fZZ7Rc"><img src="https://i.ibb.co/gMyymtY/sh.jpg" alt="sh" border="0"></a>
***

### Graph with 100 nodes: </br >
(<a href="https://ibb.co/0hbgdyv"><img src="https://i.ibb.co/Hn8WkT3/100-nodes.jpg" alt="100-nodes" border="0"></a>)

### Graph with 1000 nodes: </br >
(<a href="https://ibb.co/kBg04NN"><img src="https://i.ibb.co/wgNCS55/1000-nodes.jpg" alt="1000-nodes" border="0"></a>)
***
