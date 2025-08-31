# Programing Assignment 3: Ray Tracing & Animation (20 points)

Please review the [introduction](README.md) carefully before diving in :) This assignment is broken into two parts which build upon each other: raytracing and animation. 

Using raytracer.html as a starting point, perform the following tasks and document them in [README.md](cg-framework/README.md). **Inclusion of this file, with your documentation, is STRICTLY REQUIRED** for this assignment. 

## Raytracing (10 points)

**2a**: Implement ray tracing of an analytically defined scene, consisting of three spheres and a ground plane. The ray racer should support shadows, reflection, and refraction and the material properties of the spheres should be set to demonstrate that these effects are possible. (8 points)

**2b**: Provide user interface controls to change the position and material properties of the objects in the scene. (2 points)

Bonus points will be awarded for documented additional features,e.g., additional object types (box, cone, torus, …), soft shadows, blurry reflections, etc.

**Hints**:
- The entire raytracing algorithm can be implemented in the fragment shader (we prefer that for this class, you implement it here). The `raytracer.html` file already contains code for setting up the rays as well as a function for performing the ray-sphere intersection.
- GLSL shaders do not allow recursion, but this is also not needed to perform ray tracing. Simply use a loop with a maximum number of bounces (i.e., ray-object interactions).
- You can implement the renderer either as a classical raytracer as discussed, but it is also equally possible to implement it using ray marching of distance functions. Make sure to document what you have implemented.

## Animation (10 points)

Building on your fabulous new raytracer that you have developed, perform the following tasks and document them in your README.md file. 

**2c**: Implement a mechanism for animating the camera path using a spline curve. Provide a suitable user interface for adding/removing keyframes based on the current camera matrix. When the playback is started, the camera should move along an interpolated path defined by these keyframes and, when stopped, return to its previous position. (6 points)

**2d**: Animate other meaningful parameters, e.g., colors or light sources, using the same mechanism. (4 points)

Bonus points will be awarded for documented additional features, e.g., animation of individual objects, object deformation, interactive picking and movements of objects, etc.

**Hints**:

- You will need to decompose the view matrix into its translation, rotation, and scale components, interpolate these separately, and then compose the new interpolated view matrix.
- glMatrix provides the functions `mat4.getRotation`, `mat4.getTranslation`, and `mat4.getRotation` for extraction and `mat4.fromRotationTranslationScale` to put the matrix back together.
- The easiest way to correctly interpolate rotations is using quaternions (this is what `mat4.getRotation` extracts), using spherical linear interpolation (slerp).
- You may choose any type of spline, but Catmull-Rom splines [https://en.wikipedia.org/wiki/Centripetal_Catmull%E2%80%93Rom_spline](https://en.wikipedia.org/wiki/Centripetal_Catmull%E2%80%93Rom_spline) are a good choice for camera interpolation.
- As the interpolation result from a spline is just a combination of weighted terms, it can be done using a series of linear interpolations/spherical linear interpolations. You just need to choose the correct weighting terms.

# Acknowledgments
These programming assignments are based on material by Stefan Bruckner