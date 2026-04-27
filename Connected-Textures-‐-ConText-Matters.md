# Summary
If you would like to make a connected texture when ConText Matters is installed you have a few options. The simplest is making `ConText Matters` a dependency and then not worry about the code at all and merely worry about the resource packs. However, making it a soft dependency (where if it isn't installed the mod can still function is understandable and a recommended approach).

> [!WARNING]
> This document references how to make a connected texture 26.1 and on; Older documentation for 21.1 is still viewable, but not recommended as it has been changed substantially.


## BlockState Json
As of `26.1`, the connection logic is derived from a custom blockstate definition which looks something like
```json
{
  "neoforge:definition_type": "context_matters:connected_definition",
  "metadata": [
    {
      "type": "context_matters:full",
      "textures": [
        {
          "cardinal": "minecraft:block/redstone_block/redstone_block_cardinal",
          "full": "minecraft:block/redstone_block/redstone_block_full",
          "horizontal": "minecraft:block/redstone_block/redstone_block_horizontal",
          "none": "minecraft:block/redstone_block/redstone_block",
          "vertical": "minecraft:block/redstone_block/redstone_block_vertical"
        }
      ]
    }
  ],
  "variants": {
    "": {
      "model": "minecraft:block/redstone_block"
    }
  }
}
```
To break this down, there are 4 important details:
- Definition type `context_matters:connected_definition`
- Connection type: `context_matters:full`
- Connected texture asset locations: `"none": "minecraft:block/redstone_block/redstone_block"`
- Variants: `"model": "minecraft:block/redstone_block"`


## Definition Type
When wanting to use ConText Matters for a block's connection handling, you will need to use `"neoforge:definition_type": "context_matters:connected_definition"` or some derivation of it. If you don't know how to create your own, then it should be enough to just use the built in one here to handle most of your use cases.

## Connection Type
In ConText Mattes, there are several connection types to choose from where the most common is `full` meaning a cube that connects on all sides including its diagonal neihbors. While there is not an exhaustive list provided here, these can range anywhere from Full connection, Pillar, slabs, and more.

When merely using a resource pack you will need to choose which you'd want to use from the presets provided, but you are able to register your own handling if need be. Something that we'd like to support in the future but are rather tricky are stairs.

## Textures
For most blocks there are 5 main textures to consider: 
- `none` - No sides are connected
- `full` - All sides are connected
- `horizontal` - only the lateral sides are connecting (left and right)
- `vertical` - only the vertical sides are connecting (up and down)
- `cardinal` - only the "cardinal" sides are connecting (up, left, right, down) but not the corners.

It is important to have all 5 textures be provided to ensure the connection logic can handle the needs of your block and that the "none" is the same id as the model's texture id. 

The model for glass for example, would look like this:
```json
{
  "parent": "minecraft:block/cube_all",
  "textures": {
    "all": "minecraft:block/glass/glass"
  }
}
```
This is referenced from your blockstate definition json.

# Assets you will need

- The blockstate file with the ConText Matters definition type.
- The five textures listed above.
- The model you would normally specify in the blockstate as a variant(s) with the texture id matching the `none` id (otherwise we won't know which texture you are wanting to connect)

## Glass Texture Examples

<img width="128" height="128" alt="glass" src="https://github.com/user-attachments/assets/e9c743db-5f6b-4023-b66f-d041296c8df0" />
<img width="128" height="128" alt="glass_full" src="https://github.com/user-attachments/assets/0af359fe-e06b-4ec2-9ccc-7ba4f1915686" />
<img width="128" height="128" alt="glass_horizontal" src="https://github.com/user-attachments/assets/0dd1a1cf-2c03-439f-9d77-ef574e5d8a0e" />
<img width="129" height="129" alt="glass_vertical" src="https://github.com/user-attachments/assets/d29b9707-09d1-4a1a-9564-533fea40aa59" />
<img width="128" height="128" alt="glass_cardinal" src="https://github.com/user-attachments/assets/da9235ad-200e-46c7-8134-ab3984e71569" />


# Use

> [!IMPORTANT]
> Understandably, you may want to decouple the `ConText Matters` from the dependency chain, and in which case the recommended to make a Resource pack that is turned on when `ConText Matters` is installed and don't add it when not installed. This, however, is up to you how you wish to handle it. IF you choose the non-dependency route, do be sure that you don't load the blockstate files that depend on the definition type of  while not having `ConText Matters` installed, Otherwise you will crash! Hence the dependency on `ConText Matters` is a simpler route.

In a development environment, it is recommended to use the data gen where possible rather than make the json yourself. Both are valid options, but it is much simpler to just target a block instance in code and say "Make me the relevant jsons for this please." (I speak from experience 😄) 


## Data Generation
While I won't go into a highly detailed explanation of how to perform data generation, this is how it is done in XyCraft's usecases for cube based blocks:

```java
var textureId = content.textureId(); // minecraft:block/redstone_block/redstone_block
var model = TexturedModel.CUBE.get(content.block())
        .updateTextures(mapping -> mapping.put(TextureSlot.ALL, new Material(textureId)))
        .updateTemplate(modelTemplate -> modelTemplate.extend().build())
        .create(content.block(), blockModels.modelOutput);

var generator = new ConnectedTextureModelDefinitionGenerator(content.block())
        .variant(MultiVariantGenerator.dispatch(content.block(), BlockModelGenerators.variant(BlockModelGenerators.plainModel(model))))
        .metadata(metaBuilder -> metaBuilder.type(ConnectedTextureTypes.FULL)
                .handler(SameBlockConnectionHandler.INSTANCE) // Connection logic to connect to the same block
                .occlusionMode(OcclusionMode.SOLID_OR_SELF) // Logic for handling if the connection should be stopped when "occluded" (or hidden in the simplest way to put it)
                .addTexture(textureId) // The texture to force connected that is referenced by the model.
        );
blockModels.blockStateOutput.accept(generator);
```

`content` is a wrapper that is in XyCraft Core providing a layer between registration and data gen. So this part will likely be very different.