Picture: A Probabilistic Programming Language for Scene Perception

- I don't understand much
- seems to have a language, which is used to render 3D models, and a system (e.g. NN) which maps images to 3D models or something

### Inverse Constructive Solid Geometry

(from a 3D mesh, construct a parse tree of shapes and operations to form a CSG which reproduces the input)

InverseCSG: Automatic Conversion Of 3D Models To CSG Trees (2018)

- One of the first papers I found on the topic. Very cool!
- Can also restrict the number of primitives it can use
- It seems to mainly work with 3D rendered meshes.
- What happens when you try it on real images?

CSGNet: Neural Shape Parser for Constructive Solid Geometry (2017)

- neural approach which is faster and better wrt shape detection
- uses supervised learning and RL
- I don't think it can use more complicated curves than circles/spheres