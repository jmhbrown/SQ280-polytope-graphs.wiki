# The Basic Setup

Suppose some compact, convex polyhedron is embedded in ![](http://chart.apis.google.com/chart?cht=tx&chl=\mathbb{R}^3). 

![A cube](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/cube_graph_1.png)

From a outside observer’s viewpoint, only some of the edges and vertices are visible. Those visible faces form a graph. If the polyhedron ![](http://chart.apis.google.com/chart?cht=tx&chl=P) is centered at the origin and the viewer is at ![](http://chart.apis.google.com/chart?cht=tx&chl=v\in\mathbb{R}^3) , then let
```
g = VizGraph(P, v)
```
denote the graph formed by the visible edges and vertices.

# Questions

The original goal of this project was to see what (if anything) could be learned from studying that collection of all possible visible graphs associated with a polyhedron. With that goal in mind, we started with the following questions:

* How well can we reconstruct a polyhedra based on its visible graphs?
    i.e. Can we reconstruct the original vertex adjacency matrix? Can we decide how many sides the original polyhedra had? 
* How many visible graphs does a given polyhedra have?
* Is there a method for exhaustively finding all visible graphs?
* What sort of equivalence classes does visible graph projection induce on the unit sphere? 
    Say two vectors are equivalent if their associated graphs are isomorphic. How does this equivalence relate to other equivalence relations we could induce on a unit sphere? What do the equivalence classes look like?
* Could we visualize the equivalence classes induced by visible graphs?