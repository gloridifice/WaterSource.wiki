You can add waterlevel and thirst effect to items/fluids with datapack.

# 1.18.1
## Water level and effect Recipe (WERecipe)
This kind of recipe is used to add water level to itmes/fluids.
It's recipe type is "water_level", and it has five keys.
- ingredient: (Json object)  
Same as Vanilla Minecraft
- fluid: (String)  
Registry name of a fluid
- nbt: (Json array)  
Same as Vanilla Minecraft
- mob_effects: (Json array)  
Every json object has three values: name(String), duration(int), amplifier(int)
- water_level: (int)
- water_saturation_level: (int)

These keys is optional.  
Game will match a item stack with **ingredient, fluid and nbt** key. **Please write at least one of them.**  
Game will give Mob Effects of **mob_effect** key to player when they finish using items.