# Overview
Mesh Light Zones allow you to create volumetric lighting effects localized to a specific area. 
The area covered is defined by a Game Object called a **Light Volume Zone**, which represents a bounding box where the volumetric effects will be contained. There can be multiple active **Light Volume Zones** in a scene, but they will currently all share the same rendering settings.

# Setup
Add the **Mesh Light Zones Render Feature** to your *Universal Render Data Asset*.
Add a **Light Volume Zone** to your scene and scale it to cover the area you want to have volumetric lighting.
If it doesn't work at first, try entering play mode. 

# Settings

## General
### Name
### Render Pass Event
### Render In Scene View

## Laplacian
### Laplacian Gaussian Standard Deviation
### Laplacian Kernel Radius
### Max Laplacian Width

## Tesselation
### Chunks In Width
### Max Tesselation
### Distance Factor

## Texture Sampling
### Downsample Amount
### Patch Threshold

## Texture Blur
### Blur Gaussian Standard Deviation
### Blur Kernel Radius
### Blur Depth Falloff

## Atmosphere
### Extinction Coefficient
### Mei Scattering Coefficient
### Rayleight Scattering Coefficient
### Max Depth
### Fog Density
### Fog Color
### Ambient Color
### Extinction Color

# How it works
Producing the volumetric lighting effect is a multi-step process which can be simplified as: 
* Detect edges in the shadow map  
* Tesselate a plane along detected edges  
* Project the mesh into the scene and use it to gather depth data  
* Use the depth data to calculate atmospheric conditions for each texel  
* Overlay the atmosphere onto the camera's output  

These steps are covered in depth below: 
## Sampling the Shadow Map
light to world to shadow etc.
## Laplacian Edge Detection
generate map  
create downscaled versions
## Generate Base Mesh
compact ints
chunks
## Generate the Mesh
ping pong
parallelize quadtree
render section of mesh
edges and ceiling 
indirect draw
## Cleanup
patches
## Depth Blur
blur it
## Upsample
take 5 samples
## Composite


