This page contains extra information regarding Arabiki64.

# Textures

Because Nintendo 64 display lists require texture information, the program will request input from the user to fill in those details. This process can be automated by feeding the tool a text file with list of texture information. The texture information can be created either by hand, or using the [Chorizo](../tree/master/Sample%20Previewer) application. The syntax of the text file is as follows:
```
NAME TYPE INFO FLAGS
```
Where:
* `NAME` should be the name of the texture/material. 
* `TYPE` should be the type of the texture. Accepted values are `TEXTURE`, `PRIMCOL`, or `OMIT`. Using the `OMIT` type will prevent Arabiki64 from generating display list commands for this texture.
* `INFO` should be information relevant to the texture. If the given type was `TEXTURE`, then the width and height of the texture in texels should be given (separated by spaces). If the given type was `PRIMCOL`, then RGB values should be provided (ranging from 0 to 255, separated by spaces).
* `FLAGS` are any relevant flags for this texture. You can change cycle type, combine modes, render modes, texture filters, image format (RGBA, Color Index, etc...), image pixel size, texture modes (like mirror and clamp), or geometry modes. Most of these are Libultra specific, except the texture filter and geometry flags. All you need to do is to provide those macros, separated by spaces (please note that Arabiki does not validate whether the macro is valid or not). Example: `G_CC_2CYCLE G_RM_AA_ZB_TEX_EDGE G_RM_AA_ZB_TEX_EDGE2 G_IM_FMT_RGBA G_IM_SIZ_32b G_TX_CLAMP G_TX_CLAMP`.

You can use the `DONTLOAD` flag to prevent Arabiki64 from generating display list commands for **loading** the texture/primitive color, **but still generate the change of flags**. This is useful, for instance, if you have a dynamic texture.

Although, in order to change the texture before calling the display list, you need some sort of guarantee that said texture will always be first in the list... You can use the `LOADFIRST` flag to tell Arabiki64 to load this texture first. You obviously can't have multiple textures with this flag in one mesh.

The default flags for all textures are as follows:
```
Defualt Cycle: G_CYC_1CYCLE
Default Texture Filter: G_TF_BILERP
Default Combine Mode (For Textures): G_CC_MODULATEIDECALA G_CC_MODULATEIDECALA
Default Combine Mode (For Primitive Colors): G_CC_PRIMLITE G_CC_PRIMLITE
Default Render Mode: G_RM_AA_ZB_OPA_SURF G_RM_AA_ZB_OPA_SURF2
Default Texture Type: G_IM_FMT_RGBA
Default Texture Size: G_IM_SIZ_16b
Default Texture Modes: G_TX_MIRROR G_TX_MIRROR
Default Geometry Mode: G_SHADE | G_ZBUFFER | G_CULL_BACK | G_SHADING_SMOOTH | G_LIGHTING
```

`G_CC_PRIMLITE` is a custom combine mode that allows for mixing of primitive colors with lighting (for Libultra). Arabiki64 will generate a macro for this in your display list file.

If you wish to remove one of the default geometry modes, you can do so by listing it in the flags with an exclamation mark. For instance, if you wanted to have a texture without backface culling, you'd provide the flag: `!G_CULL_BACK`.

Each texture should be separated by a new line. For an example texture list, check [sample/CatherineTextures.txt](../tree/master/Sample%20Parser/sample/CatherineTextures.txt).


# Important note regarding texture sorting

One of the important optimization steps performed by Arabiki involves it trying to find the best texture loading order to reduce texture changes during mesh swaps. This, however, can be problematic if a specific mesh in your model has a lot of textures.

Consider a single mesh which has 9 textures. Arabiki attempts to generate all possible combinations of texture loads to determine which is best. A model with 9 textures will have 9 factorial combinations (this means 9x8x7x...x2x1 combinations, equivalent to 362,880)! It's likely that your computer won't have enough memory to sort such a model.

A bodge solution which I have included to fix this is to give the problematic mesh the `NoSort` property.

Select the problem mesh's bone in Pose Mode. Then, go to the bone tab, and scroll to the bottom. You should see a section called "Custom Properties". Add a new custom property and name it `NoSort`, its value doesn't matter, only the name. Your bone will not have its textures sorted during Arabiki's optimization stage.