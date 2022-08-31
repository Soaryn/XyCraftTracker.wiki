**WIP page.**
# Functional Block Tags
In XyCraft Core, there are a few functional block tags that you can apply to your blocks.

## Core Tags

### Bubble Columns
`xycraft:bubble_column_up` & `xycraft:bubble_column_down` allow you to add a block that behaves like magma blocks or soulsand blocks underwater without having to and manually recreate all of the logic that is hardcoded into Minecraft. You will still need to call the update methods currently when you place the block to signal to the water above the block to turn into a BubbleColumn (see MagmaBlock.java). You might be thinking, "what if I add both?": The bubble column would drag downwards.


NOTE: In v0.5.2 and earlier, the tags are incorrect and should be `xycraft:` not `xycraft_core:` My apologies for this inconvenience. To alleviate migration issues (if somehow you already added support...) simply add the other tag for a period of time, then remove after some number of versions. Won't fix the core issue, but will be setup to run without hiccup :) [All tag prefixes changed in v0.5.3 to `xycraft:`]

## Other module tags
Currently most of the externally intended used tags will be put into Core as they arrive. This is to add a layer of mod compatibility. All tags will be prefixed with `xycraft:` though regardless of module ownership to allow migrations easier.
