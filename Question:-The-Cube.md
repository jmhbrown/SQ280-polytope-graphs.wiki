We started by considering the cube whose six faces are normal to the vectors
```
( 0, 0, 1); ( 0, 1, 0); ( 1, 0, 0); ( 0, 0,-1); ( 0,-1, 0); ( 0, 0,-1)
```
Based on physical intuition alone, we can expect to find three distinct graphs. Projection along any of the surface normals (i.e. looking straight at any of the faces), we'll get the following graph:

![Surface Graphs](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/cube_graph_surface.png)

If, alternatively, we project along any other vectors of the form ![](http://chart.apis.google.com/chart?cht=tx&chl=(\cos\theta,\\;\sin\theta,\\;0)), ![](http://chart.apis.google.com/chart?cht=tx&chl=(\sin\phi,\\;0\\;,\cos\phi)), or ![](http://chart.apis.google.com/chart?cht=tx&chl=(0,\\;\sin\phi,\\;\cos\phi)) - or any scalar multiple of those vectors - we'll get a graph like this one:

![Edge Graphs](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/cube_graph_edge.png)

Any other vector will product the following graph

![Vertex Graphs](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/cube_graph_vertex.png)

Notably, every graph can be obtained by projecting along a surface, an edge, or a vertex.