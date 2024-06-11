This page contains a list of considerations to make when making models for the S64 format.


# Modeling

### Multiple UV and Colors per vertex
Sausage64 supports that by **duplicating the vertex** if one of the properties is different between vertices that share coordinates.

### Custom normals are supported
The plugin supports [split normals](https://docs.blender.org/manual/en/2.79/modeling/meshes/editing/normals.html) if using Blender 2.7, and custom edited normals in Blender 2.8 onwards. 

### Modifiers do not need to be applied
Modifiers are applied on export automatically. 

### Using the name "None"
You cannot have materials or bones named "None", as these names are reserved for when a face has no material and for when a mesh has no bones.

### Faces can only have up to 4 vertices
This limitation is purely due to the Nintendo64's restrictions.

### Materials
You can choose not to assign a material to a face. This will cause it to export with the material name "None".

### Custom bone properties
The names of custom bone properties are exported as well.

# Animation

### Models do not need animations nor bones.
This format also supports non-animated models.

### However, animations must be done via armatures
This is a limitation of the exporter's design. If you want to have a moving/rotating/scaling part, it needs to be attached to a bone. My exporter ignores object animations.

### One bone per vertex
Because this format is designed for "sausage link" animations, you can only have one bone per vertex. The vertices should also not be connected to faces from other bones, as that will probably lead to undefined behavior on export. 

### Non deformable bones are ignored.
Any bones that are marked as non deformable will be ignored on export. If you have bones that do not contain any vertices with weights on them (such as IK helper bones and pole targets), it is recommended that you select the bone in Edit or Pose mode, go to the bone tab, and ensure that "Deform" is disabled. This will help catch accidental weightings to one of these helper bones.

### Unused vertex groups can cause problems
Due to the exporter's design, if you have vertex groups which don't match any bones, you might get a warning saying `Vertex group NAMEHERE does not match any bone names`, which might result in slightly broken animations. 

To fix this, select the mesh in Object mode, go to Edit mode, press the "Object data" tab, go to vertex groups, find the group with the name in the error message, and remove it. Make sure those vertices did not have their weights messed up as a result of the removal. 

### Fake users on animations / Removing animations from export
If you do not wish for an animation to be exported, then enable "Fake User" on the action to disable it from exporting. If you're using "Fake User" to prevent the animation from getting deleted when you close Blender, then I recommend you instead push it to the NLA stack to ensure that doesn't happen. 

### The entire keyframe gets exported
Because of the format's design, any time you add a keyframe, the exporter will add a keyframe for **every bone in that frame** on export. 

### No need to bake animations
The exporter does not need you to do this as it will retrieve the animation data with the IK and constraints applied automatically. Because of the above point, baking animations is probably a bad idea.

### Scene FPS is ignored
Sausage64 assumes animations are at 30FPS. The scene FPS will have no impact on the exported file, however you can scale the animation speed to match the scene FPS on export.