**WIP page.**
# Functional Block Tags
In XyCraft Core, there are a few functional block tags that you can apply to your blocks.

## Bubble Columns
`xycraft:bubble_column_up` & `xycraft:bubble_column_down` allow you to add a block that behaves like magma blocks or soulsand blocks underwater without having to and manually recreate all of the logic that is hardcoded into Minecraft. You will still need to call the update methods currently when you place the block to signal to the water above the block to turn into a BubbleColumn (see MagmaBlock.java).



NOTE: In v0.5.2 and earlier, the tags are incorrect and should be `xycraft:` not `xycraft_core:` My apologies for this inconvenience.