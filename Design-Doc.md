Welcome to Graphene Design Doc. This document explains the design behind the library and also will provide historical context for the project. 

## Introduction
Graphene is a graph data structure and algorithms library for Ruby. It allows you to create graph networks, traverse them and perform operations on those graph networks. It was created primarily to help with the Cinchcli project. 

## Goals
The main goals of the project are

* Create a dependency/compilation free Graph library in Ruby,
* Built in common Graph operations and algorithms. 
* High algorithmic and storage efficiency.
* Support all data types in Graph nodes.
* Support both directed and undirected graphs.
* Visual output through GraphViz or in future Latex through Tikz.  

## Graph Storage and Algorithms Language Choice
As previously mentioned, this is going to be a Ruby library. But I evaluated a number of options to see if the graphs can be stored and manipulated very efficiently in other languages like Rust and interfaced with Ruby through foreign function interface (ffi). But I have decided against that as the support for any arbitrary objects in Nodes need to be given up to achieve that. More over, the current state of documentation for ffi in those languages is really bad. So this decision will be revisited sometime later to see if any major rewrites to this library are necessary.  

## Architecture
This library will be designed and implemented following strict OOP principles. All the classes in the library will be enclosed in a module called **Graphenelib**. The following are the list of classes that are going to be implemented. Detailed design docs for each class is provided below. 

* Graph - Main Class
* UnDirectedGraph - Sub Class of Graph - Specialized for UnDirected Graphs
* OrderedUnDirectedGraph - Sub Class of UnDirectedGraph - If you worry about ordering of nodes, then use this class instead of the regular UnDirectedGraph. 
* DirectedGraph - Sub Class of Graph - Specialized for Directed Graphs. 
* OrderedDirectedGraph - Sub Class of DirectedGraph - If you worry about ordering of nodes, then use this class instead of the regular DirectedGraph.

### Graph
Graph is a major placeholder class provided by the Graphene library. It wasn't designed to be used on its own as it doesn't implement several important methods like `graph.bfs` and `graph.dfs`. The **UndirectedGraph** and **DirectedGraph** classes replace the placeholders in Graph with real BFS and DFS implementation and also implement other 
algorithms. But Graph class does play an important role in providing the feature set for the library. Graph class allows you to add nodes and edges to the Graph. You can also store arbitrary key value pairs on the Graph level. The following placeholder instance methods have been implemented in the Graph class. 

* **add_data** - Add arbitrary key value pairs to the Graph. 
* **add_node** - Add a new node to the Graph. One important restriction that is placed on this method is that all the Graph nodes must have unique keys. 
* **directed?** - Placeholder method
* **length** - Placeholder method for determining the number of nodes in the Graph
* **visual_output** - Placeholder method for producing a visual output of the Graph. The output will be done through Graphviz. 