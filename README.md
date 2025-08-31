# Programming Assignments: Introduction
With these programming assignments, you will implement various features and functionalities in JavaScript and WebGL. We provide you with a small framework (see the cg-framework folder) that already implements a basic 3D renderer in WebGL, which you will extend over the course of the semester.

The framework uses the following external libraries:
 - **./js/twgl.js – TWGL: A Tiny WebGL helper library** ([https://twgljs.org/](https://twgljs.org/)): This library helps us to reduce the boilerplate code necessary to set up WebGL rendering in JavaScript and provides several other useful utilities, such as functions for vectors and matrices. Please refer to the documentation and examples for further details.
 - **./js/gl-matrix.js – glMatrix** ([https://glmatrix.net/](https://glmatrix.net/)): This library provides all the essential matrix and vector operations you will typically need and is designed to interoperate well with WebGL applications.
  - **./js/tweakpane-4.0.0.js – Tweakpane** ([https://cocopon.github.io/tweakpane/](https://cocopon.github.io/tweakpane/)): This library provides us with simple GUI elements for modifying parameters and other settings. The framework already provides a few GUI elements for manipulating the existing settings, but you should expose any additional parameters that you introduce.

In addition, we already provide you with a few useful pieces of code that will help you get started quickly. You normally should not need to make changes to any of these files. **If you do make changes, then make sure that you also submit them with your solution!**

 - **./js/arcball.js**: Implements a so-called arcball controller for camera manipulation.
 - **./js/parseobj.js**: Implements a loader for the Wavefront OBJ model file format.
 - **./js/storage.js**: Implements a persistent object store that allows persistence of settings (including loaded models) between sessions. This allows you to reload the page when you make a change and immediately observe the results
 - **./js/util.js**: Basic setup code (e.g. GUI), so your HTML is less cluttered.

 The main entry points into the frameworks are the following files:
 - **./helloworld.html**: a simple WebGL test setup. We went through how this is built up in the second coding lab session. 
 - **./meshrenderer.html**: starting point for assignment 1.
 - **./raytracer.html**: starting point for assignment 2.

## Prerequisites
You will need a GPU and browser with WebGL 2 support. All up-to-date modern browsers should be fine (Chrome, Firefox, Edge, Safari) and with respect to GPUs, most modern laptops with integrated graphics should be fine, but you might need to update your graphics drivers. 

WebGL 2 support can be verified here: [https://get.webgl.org/webgl2/](https://get.webgl.org/webgl2/). In case something does not work, this will also refer you to the support page for your browser.

## Development Setup
The HTML file can be run locally and does not require a web server, so in principle you can edit it with any text editor. However, we recommend using Visual Studio Code ([https://code.visualstudio.com/](https://code.visualstudio.com/)), which is available on all major platforms. This is also the environment that will be used in the group sessions. You are of course free to use a custom setup, but this will make it more difficult for us to help you with troubleshooting.

The following extensions for VSCode are also helpful and therefore recommended:
 - **Live Preview**: This will give you a live preview window that will automatically reload when you edit the code, providing you with instant feedback (several other extensions also do similar things, but this one will open the preview window as a VSCode tab).
 - **WebGL GLSL Editor**: This provides you with syntax highlighting for GLSL shader files (while there are many other extensions with similar functionality, this one works best for our setup with inline shaders in the HTML file).

You can install them by opening the extensions tab in the activity bar and searching for the extension name exactly as given above.

## Basic Functionality
Out of the box, our framework (in meshrenderer.html) already provides us with everything needed to render (although quite primitively) common models in the Wavefront OBJ file format [https://en.wikipedia.org/wiki/Wavefront_.obj_file](https://en.wikipedia.org/wiki/Wavefront_.obj_file). We also provide you with a set of test models (cg-models directory) that you can use during your exercises, but many (although certainly not all) files that you can find on the web should work in principle.

The load button in the “General” tab of the “Parameters” panel will allow you to load geometry (OBJ files) as well as their associated materials (MTL files) and textures (images files, typically JPG or PNG). After loading, the renderer will then display the unshaded model.

You can control the camera with mouse, touch, and keyboard controls. It can be reset to its default settings using the “Reset View” button in the “General” tab.

Mouse Controls:
 - **Rotate**: hold left button
 - **Zoom**: scroll wheel or hold right button (move up = zoom in, move down = zoom out)
 - **Pan**: hold middle button

Touch Controls:
 - **Rotate**: one-finger touch & drag
 - **Zoom**: two-finger pinch
 - **Pan**: two-finger touch & drag

Keyboard Controls:
 - **Cursor keys**: rotate in 30 degree steps
 - **Page Up/Page Down**: zoom in/out by 20%

 ## Guidelines
 -  Document all the tasks that you solved using the supplied README.md file (documentation may be in English or Norwegian). Focus on which assignments you solved and give usage instructions (e.g., how your GUI elements operate).
 - Make sure you document any extra features that were not required. Even if they are not listed in the assignments, you may get extra points for them that can compensate for points you missed out on. *Note: the total number of points cannot exceed the points available for this assignment*. 
 - Especially if this is your first time doing any graphics programming, things might be a bit overwhelming at first. In the tasks (and of course the lecture), you will receive a detailed explanation of how things work and how you can approach the tasks. However, don’t be afraid to experiment – you can always revert to the default code.
 - WebGL 2 Fundamentals (https://webgl2fundamentals.org/) is a great introduction to WebGL programming. In fact, the author is also the author of TWGL, the helper library we use in our project, and our OBJ model loader is just a small extension of theirs, so the articles there will probably answer many of your questions.
 - **Under normal circumstances, you should never need to modify any of the files in the ./js/ folder**. All required functionality can be implemented in the HTML file. For instance, the source code already contains an example of how to add custom user interface components and input bindings.
 - Despite this, we strongly encourage you to read all the code that we supply (except for the 3rd party libraries TWGL and Tweakpane), as it will help you to understand how everything works. If something is unclear, just ask us.
 - If you think that it is not possible to implement the envisioned functionality in the HTML file, it is allowed to modify the existing files, although major changes are discouraged. It’s still a good idea to ask us for feedback. In any case, please make sure to include all modified files in the final submission.
 - This goes without saying, but: **DO NOT PLAGIARIZE CODE!** We know most of the sources (in fact, we point you to many of them), so copy/paste will be detected. This does not mean that you cannot learn from tutorials and examples, but any submitted code should be yours.

## Acknowledgments
These programming assignments are based on material by Stefan Bruckner.
