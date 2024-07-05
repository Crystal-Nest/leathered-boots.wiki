## Leathered Boots

Leathered Boots are the same as their non-leathered counterparts, with the added benefits of enabling the wearer to walk on powder snow and preventing freezing. These boots are implemented by the `LeatheredBootsItem` class.  
For Forge/NeoForge, there is a specialized subclass of `LeatheredBootsItem` that overrides a few interface methods.

`LeatheredBootsItem` is a subclass of `DyeableArmorItem`, but instead of using `ArmorMaterial`, it's based on `LeatheredArmorMaterial`.  
You can retrieve the `LeatheredArmorMaterial` from a `LeatheredBootsItem` instance by calling the `getMaterial()` method.

`LeatheredArmorMaterial` is a subclass of `ArmorMaterial` and is created by passing an existing `ArmorMaterial` to it. The only difference is that the `name` property of `LeatheredArmorMaterial` is modified to `"leathered_" + armorMaterial.getName()`, all other values are copied from the given armor material.

When registering your leathered boots, you don't need to manually create `LeatheredArmorMaterial` instances; you can use your existing `ArmorMaterial`s. If you use an `ArmorMaterial`, the corresponding `LeatheredArmorMaterial` is automatically created and used. Therefore, `LeatheredArmorMaterial`s and `ArmorMaterial`s are interchangeable when registering leathered boots.

## Registering

Assuming you already have your custom armor pieces, boots in particular, and thus the `ArmorMaterial` they are made of, registering leathered boots is as easy as calling `registerBoots` in the common module:

```java
// Your class to register your mod items
public final class ItemRegistry {
  public static void register() {
    // Register all boots made of materials that are **not** fire resistant.
    LeatheredBootsManager.registerBoots(
      Constants.MOD_ID, // Use your mod ID here.
      CustomArmorMaterials.MY_ARMOR_MATERIAL
      // Optionally other of your armor materials for other pair of boots
    );

    // Register all boots made of materials that are fire resistant.
    LeatheredBootsManager.registerBoots(
      Constants.MOD_ID, // Use your mod ID here.
      true,
      CustomArmorMaterials.MY_FIRE_RESISTANT_ARMOR_MATERIAL
      // Optionally other of your armor materials for other pair of boots
    );
  }
}
```
```java
public final class CommonModLoader {
  /**
   * Initialize common operations across loaders.
   */
  public static void init() {
    ItemRegistry.register();
  }
}
```

That's it! Now your own leathered boots will be available in game, and when an entity wears them, it will be able to walk on powder snow and won't take freezing damage!
All leathered boots from all mods will be in the same tab of the creative menu.

When registering one or more leathered boots, `registerBoots` will return a `Supplier<LeatheredBootsItem>` for each registered leathered boots.

# WIP

## `LeatheredBootsManager`

`LeatheredBootsManager` is 

getBoots

getBootsStack

getKey

getModIds

## Fabric `DetailArmorBar` compatibility API

Detail Armor Bar

ArmorBarTexture wrapper

Registering armor bar textures



# Legacy

## Accessing your leathered boots
There are 2 ways to access your leathered boots:
1. Save the returned `ResourceLocation`s (`Identifier`s on Fabric) of your registered leathered boots and then use them to retrieve the registered item by calling `LeatheredBoots.getLeatheredBoots(ResourceLocation)`. This will return the associated `LeatheredBootsItem`.  
Alternatively, instead of a `ResourceLocation`, you can pass a pair of mod id and item id if, for some reason, that's more convenient for you.
2. Since anyway you need to have your custom `ArmorMaterial`s saved somewhere, you can use them to retrieve the `LeatheredBootsItem` made from it: `getLeatheredBoots(ArmorMaterial)`

It's also possible to get all registered leathered boots by calling `getLeatheredBoots()` without any parameter.

If you need to get the `ItemStack` default instance of one or all registered leathered boots, you can do all of the above, but with methods called `getLeatheredBootsStack` instead.