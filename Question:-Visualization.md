The main technical challenge was producing some visualizations of the visible graph equivalence classes.

## Process
Here's the procedure we eventually adopted:

### 1. Triangulate Sphere
We start by building or loading a triangulation of the unit sphere. See ![`triangulated_sphere`](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/src/sphere.sage#L12) for the actual code involved in this process.

### 2. Collect Visible Graphs
For each face `f_i` of `S` , with surface normal `n_i` , find the visible
graph:
```
g_i = VizGraph(P, n_i)
```

We collect these graphs into a dictionary, for later reference. See ![`get_visible_graph`](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/src/visible_graphs.sage#L47) for the code involved in building the individual graphs, and !['get_normals](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/src/visualizations.sage#L32) for the code involved in collecting the surface normals.

### 3. Build Color Scheme

We build a map between graphs and colors. This is handled in ![`build_tach_repr`](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/src/visualizations.sage#L174). Since we don't, in general, know how many unique graphs to expect until we've started running the program, there isn't a good way to ensure that a specific graph gets assigned the same colour between runs. (i.e. `#FF0000` doesn't always correspond to, say, a 4-cycle.)

### 4. Plot

Finally, we use the Tachyon ray casting engine to make an actual image. There are many good graphing libraries out there - Tachyon has some of the best integration with the Sage graphing utilities. The building of the Tachyon scene is handled in ![`build_tach_repr`](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/src/visualizations.sage#L80).

## Results

Here are some of the nicer visuals we produced.

### An Icosahedron
Projected on a triangulations with 1024 vertices:

![](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/icosa_sphere_1024.png)

With 4098 vertices:

![](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/icosa_sphere_4096.png)

### A Dodecahedron
Projected on a triangulations with 1026 vertices:

![](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/dodeca_sphere_1024.png)

With 4098 vertices:

![](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/dodeca_sphere_4096.png)

### A Buckyball
Projected on a triangulation with 1026 vertices:

![1024 Sides](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/bb_sphere_1024.png)

With 4098 vertices:

![4096 Sides](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/bb_sphere_4096.png)
