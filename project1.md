# Programing Assignment 1: Illumination & Texturing (20 points)

Please read the [introduction](README.md) carefully before diving in :) This assignment is broken into two parts which build upon each other: illumination and texturing. 

Using *meshrenderer.html* as a starting point, perform the following tasks and document them in a
document them in a [README.md](cg-framework/README.md) file that you submit with your code. **Inclusion of this file, with your documentation, is STRICTLY REQUIRED** for this assignment. 

## Illumination (10 points)

**1a**: Implement illumination using the Phong illumination model with a point light source by adapting the vertex and fragment shader. The illumination model should be evaluated per fragment. (5 points)

**1b**: Provide a user interface for modifying the light source parameters including its position, as well as ambient, diffuse, and specular contributions. (5 points)

Bonus points will be awarded for documented additional features, e.g., support for multiple light sources, different light source types, more advanced illumination models, etc.

**Hints**:
 - Think about which coordinate space lighting should be performed (multiple options are possible!) and perform the corresponding transformations.
 - Note that when a surface is transformed with a matrix $M$, the normal of the surface is transformed by a matrix transpose (`inverse(M)`) – this is often referred to as the inverse transpose, even though it’s the transpose of the inverse of the matrix (see [https://www.scratchapixel.com/lessons/mathematics-physics-for-computer-graphics/geometry/transforming-normals.html](https://www.scratchapixel.com/lessons/mathematics-physics-for-computer-graphics/geometry/transforming-normals.html))

 ## Texturing (10 points)

 **1c**: Implement texture mapping. Use the model’s textures (ambientMap, diffuseMap, specularMap) as specified in the material properties. (3 points)

**1d**: Implement tangent-space normal mapping using the bumpMap material property to add extra surface details. (3 points)

**1e**: Implement procedural bump mapping using a suitable function. Provide GUI elements to enable/disable and control the parameters of the bump function. (4 points)

Bonus points will be awarded for documented additional features, e.g., environment mapping, displacement mapping, etc.

**Hints**:
- Our OBJ loader already computes the tangents needed for normal mapping in assignment 1d, the bitangent can be easily obtained from the normal and tangent.
- In Wavefront MTL files, there is no separate field for normal maps, and most models simply use `map_Bump`, so you can assume that this is a normal map. The “windmill”, “spaceship”,
and “ogre” models, for example, have normal maps. 
- If you come across a model that only has actual bump maps (only height component), you can also use a converter like this one to generate a normal map:
[https://cpetry.github.io/NormalMap-Online/](https://cpetry.github.io/NormalMap-Online/)
- For assignment 1e, you may be able to compute the partial derivatives analytically, if you choose an appropriate function. Otherwise, you can either use finite differences or use
GLSLs built-in derivative functions:
[https://registry.khronos.org/OpenGL-Refpages/gl4/html/dFdx.xhtml](https://registry.khronos.org/OpenGL-Refpages/gl4/html/dFdx.xhtml)

# Acknowledgments
These programming assignments are based on material by Stefan Bruckner