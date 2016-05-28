### Bounding Volume Hierarchy (BVH)

I implemented a BVH with AABB which does a top down recursive build that uses the median split method. I first implemented a recursive tree traversal but this method can be very slow when the scene has a lot of primitives. I flattened the BVH tree into an array which will speed up the tree traversal. Based off the two scenes I rendered below the first image took ~180 seconds to render while the second image took ~96 seconds to render. This means I got ~1.875 speed up by doing a linear traversal of the tree. The scene only has ambient occlusion for lighting. 


![Recursive Method](https://github.com/nadr0/Simple-Scene-Renderer/blob/master/SSR/180_recursive.png)

SPP|Image Size|Render Time|# Primitives
--- | --- | --- | ---
1|512x512|180 sec | 100,001

![Iterative Method](https://github.com/nadr0/Simple-Scene-Renderer/blob/master/SSR/96_iterative.png)

SPP|Image Size|Render Time|# Primitives
--- | --- | --- | ---
1|512x512|96 sec | 100,001