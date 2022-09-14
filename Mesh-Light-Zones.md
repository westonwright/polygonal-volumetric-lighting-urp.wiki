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
Producing the volumetric lighting effect is a multi-step process that can be simplified as: 
* Detect edges in the shadow map  
* Tesselate a light-space plane along detected edges  
* Project the plane into the scene and use it to gather depth data  
* Use the depth data to calculate atmospheric conditions for each texel  
* Overlay the atmosphere onto the camera's output  

These steps are covered in-depth below:

First, for clarity we can define each coordinate space we'll be using:

* World Space

  > ![World Space](https://user-images.githubusercontent.com/57042424/190225738-cd909d7e-2430-4536-8064-e6606257646a.png)

  > The global coordinate system used by Unity.


* Light Space
  > ![Light Space](https://user-images.githubusercontent.com/57042424/190225774-65ba0b11-3eb7-4af8-b523-3b05789c7a97.png)

  > Light-space in this case is essentially world-space that is aligned to the direction of the main light. We can use this to get a normalized light-depth from each cascade.



* Cascade Space
  > ![Cascade Space](https://user-images.githubusercontent.com/57042424/190225811-571fab67-402d-48e8-a2c2-7baa86b25f42.png)

  > The coordinate system defined by each cascade in the shadow map. Shadows are orthographically projected along the direction of their light source, so each cascade will have the same rotation. However, cascades vary in their scale and translation depending on the area they are trying to cover.



* Combined Shadow Space
  > Texture-space is equivalent to the UV coordinates of our soon-to-be Laplacian map. Our ultimate goal is to translate shadow data from texture space to cascade space. The Laplacian map exists in light-space. I'll go into further explanation of this diagram later (forgive the complexity).

## Sampling the Shadow Map
In order to perform edge detection on the shadow map, we must find a way to seamlessly combine all cascades contained within the shadow map. Each cascade exists in its own coordinate space, so we need to be able to translate from cascade-space coordinates to world-space, light-space, and texture-space.

![Combined Shadow Space](https://user-images.githubusercontent.com/57042424/190242511-787f2bb3-86a6-4d86-a653-b4a639d87301.png)

![Cascade Textures](https://user-images.githubusercontent.com/57042424/190244790-1a183cb4-7402-4060-846f-d02d71de20a4.png)

![Combined Shadow Texture](https://user-images.githubusercontent.com/57042424/190244801-06e3a688-92a4-4e01-ae20-ec54d84bc39f.png)


It may be difficult to picture, but the basic process is to get the light-space position of each texel in our Laplacian map. This does not have any depth (y-axis) information. We then translate that to world space and then to shadow space for each shadow cascade. Once we have done this, we can sample each cascade's depth. Using this depth (y-axis) along with the shadow coordinates we obtained earlier, we can transform back into world space to get coordinates that have been projected along the shadow's direction. We use this to compare distances along with various other calculations to determine which cascade can provide the best results (smaller cascades are preferable because they are higher resolution). Once everything has been filtered out, we are left with a single world-space position which we transform into light-space to get its depth (y-axis) relative to the light. 

## Laplacian Edge Detection
generate map  
create downscaled versions
## Generate Base Mesh
compact ints
chunks
## Generate and Render the Mesh

![Light Calculations](https://user-images.githubusercontent.com/57042424/190245250-59dfb109-7af0-4989-a26f-c3d1b762f00d.png)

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


