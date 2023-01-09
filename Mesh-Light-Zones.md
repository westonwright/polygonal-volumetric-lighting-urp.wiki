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

