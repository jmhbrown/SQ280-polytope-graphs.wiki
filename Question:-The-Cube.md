We started by considering the cube whose six faces are normal to the vectors
```
( 0, 0, 1); ( 0, 1, 0); ( 1, 0, 0); ( 0, 0,-1); ( 0,-1, 0); ( 0, 0,-1)
```
Based on physical intuition alone, we can expect to find three distinct graphs. Projection along any of the surface normals (i.e. looking straight at any of the faces), we'll get the following graph:

![Surface Graphs](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/cube_graph_surface.png)

If, alternatively, we project along any other vectors of the form

![](http://chart.apis.google.com/chart?cht=tx&chs=25&chl=(\lambda\cos\theta,%5C%3B\lambda\sin\theta,%5C%3B0),%5C%3B(\lambda\sin\phi,%5C%3B0,%5C%3B\lambda\cos\phi),%5C%3B(0,%5C%3B\lambda\sin\phi,%5C%3B\lambda\cos\phi),%5C%3B%5C%3B\lambda\in\mathbb{R}\setminus%5C%7B0%5C%7D)


We'll get a graph like this one:

![Edge Graphs](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/cube_graph_edge.png)

All other vectors will produce the following graph

![Vertex Graphs](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/cube_graph_vertex.png)

Notably, every graph can be obtained by projecting along a surface, an edge, or a vertex. This is not always the case. (See [[the buckyball|Question:-Visualization#a-buckyball]] example - this polyhedron has only 5 distinct graphs associated with projections along its vertices, edges, and faces but we managed to find 44 distinct graphs.)