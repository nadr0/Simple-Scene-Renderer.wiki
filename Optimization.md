### Bounding Volume Hierarchy (BVH)

I implemented a BVH with AABB which does a top down recursive build that uses the median split method. I first implemented a recursive tree traversal but this method can be very slow when the scene has a lot of primitives. I flattened the BVH tree into an array which will speed up the tree traversal. Based off the two scenes I rendered below the first image took ~180 seconds to render while the second image took ~96 seconds to render. This means I got ~1.875 speed up by doing a linear traversal of the tree. The scene only has ambient occlusion for lighting. 

When testing the run time of the tree traversal my BVH tree nodes were 40 bytes and I reduced the size to 32 bytes to fit better in the cache. The image rendered only took ~78 seconds which is about ~1.23 speed up from the flattened method with 40 byte nodes.

Recursive (40B)|Flattened (40B)| Flattened (32B)
--- | --- | ---
180 sec| 96 sec | 78 sec 

Overall I got ~2.3 speed up from when I started. 

A great resource for spatial data structures and ways to optimize them [ [PBRT Chapter 4] ](http://www.pbrt.org/chapters/pbrt-2ed-chap4.pdf)

##### Ray-Box Intersection 
In chapter 4 of PBRT it outlines a different method for testing ray-box intersections to get a speed up. I implemented this intersection test and it resulted in a slower run time. I tried a few different ways to change up my classes to account for the new intersection test only to still get slower run times. Here is the original paper [ [Williams et al (2005)] ](http://people.csail.mit.edu/amy/papers/box-jgt.pdf).

***

![Recursive Method](https://github.com/nadr0/Simple-Scene-Renderer/blob/master/SSR/images/180_recursive.png)

SPP|Image Size|Render Time|# Primitives
--- | --- | --- | ---
1|512x512|180 sec | 100,001

![Iterative Method](https://github.com/nadr0/Simple-Scene-Renderer/blob/master/SSR/images/96_iterative.png)

SPP|Image Size|Render Time|# Primitives
--- | --- | --- | ---
1|512x512|96 sec | 100,001

![Smaller Size](https://github.com/nadr0/Simple-Scene-Renderer/blob/master/SSR/images/78%2C%2032byte.png)

SPP|Image Size|Render Time|# Primitives
--- | --- | --- | ---
1|512x512|78 sec | 100,001