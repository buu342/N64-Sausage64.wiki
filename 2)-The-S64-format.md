This page covers the S64 model format. The models themselves are stores in text format, to simplify parsing.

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
The `ROOT` keyword specifies the mesh's displacement from the world origin (0,0,0). All the vertex coordinates are given in relation to (0, 0, 0). The root is given for animations, so that transformations can be applied correctly to the mesh later on. The root is, specifically, the position of this particular mesh's bone's head in Blender.

### Vertices
The start of the list of vertices in the mesh is indicated with the `BEGIN VERTICES` keyword, and terminates with the `END VERTICES` keyword. Between the two keywords is the list of vertices, and each vertex is described as such:
```c
x y z xn yn zn r g b u v
```
Where `x y z` are the coordinates of the vertex, `xn xy xz` are the normalized direction vector of the vertex, `r g b` represent the vertex's color, and `u v` represent the vertex's UV coordinates. The color and UV information will, in the future, be moved to another place to allow support for multiple colors and UVs per vertex.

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