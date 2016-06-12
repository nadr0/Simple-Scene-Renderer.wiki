I will be updating this section with different rendered images that show off the features of the ray tracer. 

**Types of Images:** 
* [Path Tracing](https://github.com/nadr0/Simple-Scene-Renderer#rendered-images)
* [Ambient Occlusion](#ambient-occlusion)
* [Area Lights](#area-lights)
* [Area Lights & Ambient Occlusion](#area-lights--ambient-occlusion)
* [Depth of Field](#depth-of-field)

#### Ambient Occlusion
![Ambient Occlusion - Cow](https://github.com/nadr0/Simple-Scene-Renderer/blob/master/SSR/images/ambient_1.png)

SPP|Image Size|Render Time|# Primitives
--- | --- | --- | ---
128|512x512|874 sec | 5805

![Ambient Occlusion - Spheres](https://github.com/nadr0/Simple-Scene-Renderer/blob/master/SSR/images/ambient_2%2C73%2C256.png)

SPP|Image Size|Render Time|# Primitives
--- | --- | --- | ---
256|512x512| 73 sec | 26

![Ambient Occlusion - Dragon](https://github.com/nadr0/Simple-Scene-Renderer/blob/master/SSR/images/ambient_16_46mins.png)

SPP|Image Size|Render Time|# Primitives
--- | --- | --- | ---
16|512x512| 46 mins | 100,001

![Ambient Occlusion - Buddha](https://github.com/nadr0/Simple-Scene-Renderer/blob/master/SSR/images/ambient_128_4.5h.png)

SPP|Image Size|Render Time|# Primitives
--- | --- | --- | ---
128|512x512| 4.5 hours| 100,001

***

#### Area Lights
![Area Light Rectangle](https://github.com/nadr0/Simple-Scene-Renderer/blob/master/SSR/images/arealight_rectangle.png)

SPP|Image Size|Render Time|# Primitives
--- | --- | --- | ---
64|512x512|46 sec | 8

![Area Light Disk](https://github.com/nadr0/Simple-Scene-Renderer/blob/master/SSR/images/arealight_disk.png)

SPP|Image Size|Render Time|# Primitives
--- | --- | --- | ---
64|512x512|50 sec | 8

***

#### Area Lights & Ambient Occlusion

![microfacet brdf](https://github.com/nadr0/Simple-Scene-Renderer/blob/master/SSR/images/512%2C%20240s%2C%20ambient%2C%20micro%2C%20area.png)

SPP|Image Size|Render Time|# Primitives
--- | --- | --- | ---
512|512x512|240 sec | 26

microfacet BRDF (Cook Torrance) with varying roughness values 

***

#### Depth of Field

![depth of field](https://github.com/nadr0/Simple-Scene-Renderer/blob/master/SSR/images/144s%2C256%2C512x512.png)


SPP|Image Size|Render Time|# Primitives
--- | --- | --- | ---
256|512x512|144 sec | 26

![depth of field ](https://github.com/nadr0/Simple-Scene-Renderer/blob/master/SSR/images/296s%2C401%2C256spp.png)

SPP|Image Size|Render Time|# Primitives
--- | --- | --- | ---
256|512x512|296 sec | 401
