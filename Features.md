Currently, this package only supports volumetric lighting for the main directional light in the scene through the two options below:

# [Mesh Light Zones](https://github.com/westonwright/polygonal-volumetric-lighting-urp/wiki/Mesh-Light-Zones)
**Mesh Light Zones** allows you to create volumetric lighting effects localized to a specific area. You can use multiple zones within a scene, however, they will share all rendering settings in the current version of the package. Using multiple zones may also hurt performance if high enough settings are used.

# [Mesh Light Global](https://github.com/westonwright/polygonal-volumetric-lighting-urp/wiki/Mesh-Light-Global)
**Mesh Light Global** allows you to have volumetric light that is always localized to the current rendering camera. This option may have a higher performance cost because of the wider area it can cover.