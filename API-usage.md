## Registering your leathered boots
Supposing you already have your own `ArmorMaterial`(s) for your custom armor suit(s), and thus also for all your non-leathered boots, registering their leathered version is as easy as doing the following during your mod initialization:
```java
// Register all boots made of materials that are not fire resistant.
LeatheredBoots.registerLeatheredBoots(
  ModLoader.MOD_ID, // Your mod id.
  CustomArmorMaterial.CUSTOM_MATERIAL
  // Other custom materials...
);
// Register all boots made of materials that are fire resistant.
LeatheredBoots.registerLeatheredBoots(
  ModLoader.MOD_ID, // Your mod id.
  true,
  CustomArmorMaterial.FIRE_RESISTANT_MATERIAL
  // Other custom fire resistant materials...
);
```
That's it! Now your own leathered boots will be available in game, and when an entity wears them, it will be able to walk on powdered snow and won't take freezing damage!  
All leathered boots from all mods will be in the same tab of the creative menu.

When registering one or more leathered boots, the registering method will return all `ResourceLocation`s (`Identifier`s on Fabric) of successfully registered leathered boots.

## Accessing your leathered boots
There are 2 ways to access your leathered boots:
1. Save the returned `ResourceLocation`s (`Identifier`s on Fabric) of your registered leathered boots and then use them to retrieve the registered item by calling `LeatheredBoots.getLeatheredBoots(ResourceLocation)`. This will return the associated `LeatheredBootsItem`.  
Alternatively, instead of a `ResourceLocation`, you can pass a pair of mod id and item id if, for some reason, that's more convenient for you.
2. Since anyway you need to have your custom `ArmorMaterial`s saved somewhere, you can use them to retrieve the `LeatheredBootsItem` made from it: `getLeatheredBoots(ArmorMaterial)`

It's also possible to get all registered leathered boots by calling `getLeatheredBoots()` without any parameter.

If you need to get the `ItemStack` default instance of one or all registered leathered boots, you can do all of the above, but with methods called `getLeatheredBootsStack` instead.

## `LeatheredArmorMaterial`
All `LeatheredBootsItem`s are actually made from a `LeatheredArmorMaterial` rather than a plain `ArmorMaterial`.  
A `LeatheredArmorMaterial` is created simply by passing down another existing `ArmorMaterial` to copy its values.  
When registering your leathered boots, you don't have to pass `LeatheredArmorMaterial`s, your already existing `ArmorMaterial`s will be just as good. Anyway, if you provide `ArmorMaterial`s, `LeatheredArmorMaterial`s are automatically created and used for the leathered boots.

However, if you wish to save your custom `LeatheredArmorMaterial`s made from your custom `ArmorMaterial`s you can do so and use them when registering your leathered boots. `LeatheredArmorMaterial`s and `ArmorMaterial`s are interchangeable when registering leathered boots.

Remember that you can always get back the `LeatheredArmorMaterial` from a `LeatheredBootsItem` by calling `getMaterial()`.