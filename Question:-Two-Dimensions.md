As a sanity check, we consider the analogous situation in two dimensions. Instead of associating a planar graph to each 3D projection vector, we count the number of visible vertices associated with each 2D projection vector. 

How much information can we capture based only on this vertex counting? The answer seems to be 'not much'. Here are some basic observations:
* We can get a lower bound on the number of vertices - an `n`-gon will have a most `n` vertices visible at any one time.
* If we ever count exactly two vertices, then we'll know that the original polygon has two adjacent non-obtuse angles.

This is a long way from letting us rebuild the original polygon. For example, here's the situation with a triangle verses a square. 

![2D 'Graphs'](https://github.com/jmhbrown/SQ280-polytope-graphs/blob/master/docs/figures/2d_graphs.png)

Both always have either 2 or 3 visible vertices, so we could not distinguish between the two shapes based only on the projections.