# Relevance
On the surface, mesh splitting could have some interesting gameplay uses. In a cooking game, you could use it to dynamically slice the ingredients you want. It could also be used to cut plants or trees in a logging simulator game. This was actually done in Farming Simulator 15. However, these things can be done with triangle-based mesh splitting, so where would be the use case of Polygon Based Mesh Splitting? One use case is in voronoi based destruction systems. 

![Screenshot_1](https://user-images.githubusercontent.com/37859544/99002050-28572f80-253c-11eb-929e-f2c27586f5d1.png)

Voronoi Based Destruction systems that work on triangle meshes will do a significant amount of mesh slicing. As seen in this Figure above, slicing triangles will create many ill-shaped triangles. This not only increases the number of triangles we need to cut it also may cause 'degenerate' triangles that are extremely skinny or have vertices that are too close to each other. 

![Screenshot_2](https://user-images.githubusercontent.com/37859544/99003296-2c844c80-253e-11eb-8289-91e038557e13.png)

Another benefit of polygon-based mesh splitting is island detection. The idea is that creating these polygons does require having adjacency information on the mesh. We can then use this adjacency information to detect parts of the sliced mesh that are separate from one another. The Figure above shows an example of the result of island detection. This is quite important in dynamic destruction; we do not want to create a singular collider from 2 disjoint fracture pieces.

