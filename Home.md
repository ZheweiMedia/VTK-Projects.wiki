## Welcome to the VTK-Projects wiki!

#### Note book:

#### [6. Volume Rendering](https://www.cs.purdue.edu/homes/cs530/slides/8_Volume_Rendering.pdf)
##### Isosurfaces for surface rendering.
###### Contour lines
       • Images (2D) → curves

       • Volumes (3D) → surfaces

###### Marching cubes (Lorensen & Cline 87)

       • Triangulated surface at a given isovalue

###### Isosurfacing is "binary". We cannot see the pixels or vortex in the volume.
###### For surfacing rendering, we need to extract isosurface, then separate them as triangles, then rendering. For volume rendering, we directly go to rendering.
###### So for volume rendering, what can make sure we can see into the volume? 
       • Color and opacity
###### Color has 3 elements, opacity has 1.
###### Pixel Compositing Schemes: 
       • first pixel, average, or maximum pixel value, accumulation.
##### Ray-casting
###### Volume Density Optical Model
       • Usually the transfer functions are given as a linear or piecewise linear function, or as a lookup table.

#### [8. Transfer Functions for Direct Volume Rendering](https://www.cs.purdue.edu/homes/cs530/slides/9_Transfer_Functions.pdf)

###### Get raw value, then transfer function, then we get color value and opacity value.

