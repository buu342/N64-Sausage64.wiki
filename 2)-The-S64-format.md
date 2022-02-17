This page covers the S64 model format. The models themselves are stored in text format, to simplify parsing.

# Comments
The S64 model format supports C style comments, IE:
```c
// This is a single comment line

/*
    This is a
    multi-line
    comment.
*/
```

# Coordinate System
All the coordinates are given in a right handed coordinate system (IE OpenGL), where positive Z is the Up vector (your thumb), X is the forward vector (your index finger), and Y is the right vector (your middle finger). This is exactly the same as Blender's coordinate system.

# Meshes
A mesh is a collection of vertices and faces. Each mesh begins with the word `BEGIN MESH`, followed by a unique name, and ends with `END MESH` and the same mesh name. The name of the mesh will be the name of the Bone which is attached to it. If the mesh is named `None`, then that means it did not have any associated bone and will not animate.

### Root
The `ROOT` keyword specifies the mesh's displacement from the world origin (0, 0, 0). All the vertex coordinates are given in relation to (0, 0, 0). The root is given for animations, so that transformations can be applied correctly to the mesh later on. The root is, specifically, the position of this particular mesh's bone's head in Blender.

### Properties
The `PROPERTIES` keyword specifies a list of custom properties to apply to this mesh, separated by spaces. These custom properties can be used for whatever the parser wants (for example, marking a bone as a [Billboard](http://www.opengl-tutorial.org/intermediate-tutorials/billboards-particles/billboards/)). This keyword is optional.

### Vertices
The start of the list of vertices in the mesh is indicated with the `BEGIN VERTICES` keyword, and terminates with the `END VERTICES` keyword. Between the two keywords is the list of vertices, and each vertex is described as such:
```c
x y z xn yn zn r g b u v
```
Where `x y z` are the coordinates of the vertex, `xn yn zn` are the normalized direction vector of the vertex, `r g b` represent the vertex's color (ranging from 0 to 1), and `u v` represent the vertex's UV coordinates (with (0, 0) representing the upper left coordinate of the texture, (1,1) the bottom right). The color and UV information will, in the future, be moved to another place to allow support for multiple colors and UVs per vertex.

### Faces
The start of the list of faces in the mesh is indicated with the `BEGIN FACES` keyword, and ends with the `END FACES` keyword. Between the two keywords is the list of faces. The first number represents the amount of vertices that make up this mesh, being either `3` or `4`. If `3` is the starting number, then three vertex indices are displayed, with their indices matching up to the value in the list of vertices (with the first vertex having an index of `0`). If `4` was the starting number, then 4 vertex indices are given. The vertex indices are given in a specific order (specifically, anti-clockwise), as it matters for the direction of the constructed triangle. Finally, at the end of the face definition, the texture name is given. If the texture name is `None`, then that means the face has no texture and instead uses vertex colors only.

### Example Model
The following is the Blender default cube in s64 format:
```c
BEGIN MESH None
ROOT 0.0000 0.0000 0.0000
BEGIN VERTICES
1.0000 1.0000 -1.0000 0.5773 0.5773 -0.5773 1.0000 1.0000 1.0000 0.0000 0.0000
1.0000 -1.0000 -1.0000 0.5773 -0.5773 -0.5773 1.0000 1.0000 1.0000 0.0000 0.0000
-1.0000 -1.0000 -1.0000 -0.5773 -0.5773 -0.5773 1.0000 1.0000 1.0000 0.0000 0.0000
-1.0000 1.0000 -1.0000 -0.5773 0.5773 -0.5773 1.0000 1.0000 1.0000 0.0000 0.0000
1.0000 1.0000 1.0000 0.5773 0.5773 0.5773 1.0000 1.0000 1.0000 0.0000 0.0000
-1.0000 1.0000 1.0000 -0.5773 0.5773 0.5773 1.0000 1.0000 1.0000 0.0000 0.0000
-1.0000 -1.0000 1.0000 -0.5773 -0.5773 0.5773 1.0000 1.0000 1.0000 0.0000 0.0000
1.0000 -1.0000 1.0000 0.5773 -0.5773 0.5773 1.0000 1.0000 1.0000 0.0000 0.0000
END VERTICES
BEGIN FACES
4 0 1 2 3 Material
4 4 5 6 7 Material
4 0 4 7 1 Material
4 1 7 6 2 Material
4 2 6 5 3 Material
4 4 0 3 5 Material
END FACES
END MESH None
```

# Animations
Animations start with the `BEGIN ANIMATION` keyword, followed by the animation name. Similarly, they end with the `END ANIMATION` keyword, followed by the animation name. Animations are composed of keyframes

### Keyframe
Each keyframe begins with the `BEGIN KEYFRAME` keyword, followed by the starting time of the keyframe. Similarly, each keyframe ends with `END KEYFRAME`, followed by the same start time. Keyframe numbers do not need to be concurrent, as the animation data between two keyframes can be interpolated.

Between the `BEGIN` and `END` keywords is the animation data for each mesh (bone). The number of meshes in each keyframe should always match the number of meshes in total. The frame data for each mesh is in the following format:
```c
NAME x y z xr yr zr xs ys zs
```
Where `NAME` is the name of the mesh, `x y z` is the displacement, `xr yr zr` is the rotation on each axis in **radians**, and `xs ys zs` is the scale in each axis. 

The displacement is relative to the rest position, and the rotation + scale is relative to the mesh without any transformations. This means that, to apply a rotation properly, the mesh must first be moved to (0, 0, 0) by displacing it with the inverse of the `ROOT` value, scaled + rotated + and moved (in that order) according to the frame data, and then positioned back to the correct place by displacing it with the `ROOT`value.

The s64 format can be extended later on to only specify keyframes on bones which change, which will reduce the filesize at the expense of making implementing the animations more complicated (and potentially heavier on the CPU).

### Example Animation
The following animation demonstrates a single mesh named `Bone` in its rest position (The mesh's ROOT is (1, 1, 1)), displacing on X by 10 coordinates after 5 keyframes, rotating on the Y axis by 15 degrees after another 5 keyframes, and finally returning to its rest position and angle after 10 keyframes:
```c
BEGIN ANIMATION Action
BEGIN KEYFRAME 0
Bone 0.0000 0.0000 0.0000 0.0000 0.0000 0.0000 1.0000 1.0000 1.0000
END KEYFRAME 0
BEGIN KEYFRAME 5
Bone 10.0000 0.0000 0.0000 0.0000 0.0000 0.0000 1.0000 1.0000 1.0000
END KEYFRAME 5
BEGIN KEYFRAME 10
Bone 10.0000 0.0000 0.0000 0.0000 0.2618 0.0000 1.0000 1.0000 1.0000
END KEYFRAME 10
BEGIN KEYFRAME 20
Bone 0.0000 0.0000 0.0000 0.0000 0.0000 0.0000 1.0000 1.0000 1.0000
END KEYFRAME 20
END ANIMATION Action
```