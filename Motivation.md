# The Basic Setup

Suppose some compact, convex polyhedron is embedded in ![](http://chart.apis.google.com/chart?cht=tx&chl=\mathbb{R}^3). 

![A cube](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/cube_graph_1.png)

From a outside observer’s viewpoint, only some of the edges and vertices are visible. Those visible faces form a graph. If the polyhedron ![](http://chart.apis.google.com/chart?cht=tx&chl=P) is centered at the origin and the viewer is at ![](http://chart.apis.google.com/chart?cht=tx&chl=v\in\mathbb{R}^3) , then let
```
g = VizGraph(P, v)
```
denote the graph formed by the visible edges and vertices.

# Questions

The original goal of this project was to see what (if anything) could be learned from studying the visible graphs associated with a polyhedron. Here were some of the questions we considered:

### How well can we reconstruct a polyhedra based on its visible graphs?
Can we reconstruct the original vertex adjacency matrix? Can we decide how many sides the original polyhedra had? This was my original question. To start, we considered the case in [[two dimensions|Question:-Two-Dimensions]].

### How many visible graphs does a given polyhedra have?
This turned out to be the first major hurdle. We started by considering the situation with a [[cube|Question:-The-Cube]] before studying small, [[randomly generated polyhedron|Question:-Random-Polyhedra]].

### Is there a method for exhaustively finding all visible graphs?
This turned out to be the main focus of the project. We did some work on [[visualizing|Question:-Visualization]] the [[equivalence classes|Question:-Equivalence-Classes]] induced by the visible graphs.

