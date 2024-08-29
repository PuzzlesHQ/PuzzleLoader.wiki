## Advance features
here a quick list of features!
* Custom Items & blocks
* multi texture for Items
* Custom Block entities
* Custom Commands
* Zone generators (Custom world generator)
* Customization your Mod page (Mod's bottom page in ModMenu)

_notes: most of these features are already available in the mod example_

## How To guide 

[dataMods]() can be add into the jar of your mod, good for if you want to add a base block!

before we go down the list, Your Mod class file need to have `PuzzleRegistries.EVENT_BUS.register(this);` <br>
inside `onInit()` method. This is necessary to register most of the features!

### Items
To create an Item in java do the following...
1. create class & implements `IModItem`.
2. import the necessary method `IModItem` needs.
3. now in Mod class in `onInit()` do `IModItem.registerItem(new YOUR_ITEM_CLASS());`
4. to add an texture call `addTexture(IModItem.MODEL_2_5D_ITEM, new ResourceLocation(Constants.MOD_ID, "textures/items/TEXTURE_NAME.png"))` in your Item class Constructor.

5. if your item need to have multiple texture use the same `addTexture`
6. to forces Item texture to change use `setCurrentEntry`.

### Blocks
To create an Block copy the class the [ExampleMod Block](https://github.com/PuzzleLoader/ExampleMod/blob/master/src/main/java/org/example/exmod/blocks/Bedrock.java#L21)
* `generator.createBlockState` allow puzzle to know how to render the block & generate it's Block States!
* `generator.addBlockEntity` is there to register a Block Entity.

### Commands
creating an Command is simple `CommandManager.literal("YOURCOMMAND")` use [ExampleMod Command](https://github.com/PuzzleLoader/ExampleMod/blob/master/src/main/java/org/example/exmod/commands/Commands.java) as a guide.