## `LeatheredBoots` class
* `registerLeatheredBoots(String, boolean, ArmorMaterial)` / `registerLeatheredBoots(String, ArmorMaterial)`  
  Creates and registers for a mod, specified by the mod id `String` parameter, a new `LeatheredBootsItem` made from the given `ArmorMaterial`.  
  Returns the `ResourceLocation` (`Identifier` on Fabric) used in the API to store the item if the registration was successful, `null` otherwise.  
  The optional `boolean` parameter indicates whether the boots should be fire resistant (like netherite ones), defaults to `false`.

* `registerLeatheredBoots(String, boolean, List<ArmorMaterial>)` / `registerLeatheredBoots(String, List<ArmorMaterial>)`  
  Creates and registers for a mod, specified by the mod id `String` parameter, as many new `LeatheredBootsItem` as given `ArmorMaterial`s.  
  Returns a `List<ResourceLocation>` (`List<Identifier>` on Fabric) with all the keys used in the API to store the successfully registered items.  
  The optional `boolean` parameter indicates whether the boots should be fire resistant (like netherite ones), defaults to `false`.

* `registerLeatheredBoots(String, boolean, ArmorMaterial...)` / `registerLeatheredBoots(String, ArmorMaterial...)`  
  Same as above, but takes `varargs` rather than a `List`.
  
* `getLeatheredBoots()`  
  Returns all registered `LeatheredBootsItem`s.

* `getLeatheredBoots(Identifier)` / `getLeatheredBoots(String, String)`  
  Returns the `LeatheredBootsItem` registered with the given `ResourceLocation` (`Identifier` on Fabric) / mod id and item id, `null` if no `LeatheredBootsItem` could be found.

* `getLeatheredBoots(ArmorMaterial)`  
  Returns the registered `LeatheredBootsItem` made of the given `ArmorMaterial`, `null` if no `LeatheredBootsItem` could be found.

* `getLeatheredBootsStack()`  
  Returns the default `ItemStack` instances of all registered `LeatheredBootsItem`s.

* `getLeatheredBootsStack(Identifier)` / `getLeatheredBootsStack(String, String)`  
  Returns the `LeatheredBootsItem` registered with the given `ResourceLocation` (`Identifier` on Fabric) / mod id and item id, `null` if no `LeatheredBootsItem` could be found.

* `getLeatheredBootsStack(ArmorMaterial)`  
  Returns the registered `LeatheredBootsItem` made of the given `ArmorMaterial`, `null` if no `LeatheredBootsItem` could be found.

* `getModIds()`  
  Returns the list of all mod ids that have registered at least one `LeatheredBootsItem`.

* `getKeyFor(ArmorMaterial)`  
  Returns the `ResourceLocation` (`Identifier` on Fabric) that would be given to a `LeatheredBootsItem` of the given `ArmorMaterial` when registered.  
  Note: this does not grant that such a `LeatheredBootsItem` has actually been registered.

## `LeatheredArmorMaterial` class
`LeatheredArmorMaterial` is nothing more than a simple implementation of `ArmorMaterial`, with the peculiarity that to create one it takes an existing `ArmorMaterial` to copy its properties.  
The `LeatheredArmorMaterial` class also contains some public static properties: the instances of `LeatheredArmorMaterial`s for Vanilla `ArmorMaterial`s.