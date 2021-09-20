This page contains a list of considerations to make when making models for the S64 format.


# Modeling

### One UV map and color per vertex
Currently, the format appends the UV and color data to each vertex directly, which means you cannot have a single vertex share multiple different UV coordinates or colors. If you wish to support this on your model, you are required to manually split the vertices (IE having two vertices in the exact same location, just with different data). **This is likely going to change in a future version of the format**. If splitting the vertices causes problems (IE, the vertex normals cause the edges to look sharp), well you're in luck, because:

### Custom normals are supported
The plugin supports [split normals](https://docs.blender.org/manual/en/2.79/modeling/meshes/editing/normals.html) if using Blender 2.7, and custom edited normals in Blender 2.8 onwards. 

### Modifiers do not need to be applied
Modifiers are applied on export automatically. 

### Using the name "None"
You cannot have materials or bones named "None", as these names are reserved for when a face has no texture and for when a mesh has no bones.

### Faces can only have up to 4 vertices
This limitation is purely due to the Nintendo64's restrictions. Because of that, **this is likely going to change in a future version of the format**.

### Materials
You can choose not to assign a material to a face. This will cause it to export with the material name "None".

# Animation

### Models do not need animations nor bones.
This format also supports non-animated models.

### However, animations must be done via armatures
This is a limitation of the exporter's design. If you want to have a moving/rotating/scaling part, it needs to be attached to a bone. My exporter ignores object animations.

### One bone per vertex
Because this format is designed for "sausage link" animations, you can only have one bone per vertex. The vertices should also not be connected to faces from other bones, as that will probably lead to undefined behavior on export. 

### Non deformable bones are ignored.
Any bones that are marked as non deformable will be ignored on export. If you have bones that do not contain any vertices with weights on them (such as IK helper bones and pole targets), it is recommended that you select the bone in Edit or Pose mode, go to the bone tab, and ensure that "Deform" is disabled. This will make exporting *slightly* faster.

### Unused vertex groups can cause problems
Due to the exporter's design, if you have vertex groups which are unused, you might get an error saying `Vertex group NAMEHERE does not match any bone names`. To fix this, select the mesh in Object mode, go to Edit mode, press the "Object data" tab, go to vertex groups, find the group with the name in the error message, and remove it. Make sure those vertices did not have their weights messed up as a result of the removal. This error message is not really necessary and will probably be removed in a future version of the exporter.

### Join objects that share bones
Due to a bug that I haven't had the patience to track down yet, if you have two separate objects that share a bone, one of those objects might not get exported. This will be fixed in a future version of the exporter. For now, you'll need to merge the two objects together. If you prefer, you can merge all the objects into one, you're not required to have separate meshes at all. You can even have separate armatures!

### Fake users on animations / Removing animations from export
If you do not wish for an animation to be exported, then enable "Fake User" on the action to disable it from exporting. If you using "Fake User" to prevent the animation from getting deleted when you close Blender, then I recommend you instead push it to the NLA stack to ensure that doesn't happen. 

### The entire keyframe gets exported
Because of the format's design, any time you add a keyframe, the exporter will add a keyframe for **every bone in that frame**.

### No need to bake animations
The exporter does not need you to do this as it will retrieve the animation data with the IK and constraints applied automatically. Because of the above point, baking animations is probably a bad idea.

### 360 rotations
Due to a limitation of Blender's API, rotations that go above 360 (or below 0) are rolled over and, therefore, the exporter will not know which direction a bone was rotating at the time. Therefore, if you wish to have a 360 degree rotation, you will need to add a keyframe before and after the 360 rotation happens. This can be remedied in a future version of the exporter, but for now I'm not sure how to best tackle. 

### Scene FPS is ignored
The scene FPS will have no impact on the exported file. This is likely to change in a future version of the format.