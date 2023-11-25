Before jumping to using the API a few steps are required to make it work properly.  

## Adding Leathered Boots as a dependency
Leathered Boots mod files are hosted by CurseForge, so to add it as a dependency you can follow the tutorial on [CurseMaven](https://www.cursemaven.com/).  
In short, here's an example of the code to put in your `build.gradle` file:  
```groovy
/*
 * Other stuff
 */
repositories {
  /* 
   * Other repositories
   */
  maven {
    url "https://cursemaven.com"
    content {
      includeGroup "curse.maven"
    }
  }
}
dependencies {
  /* 
   * Other dependencies
   */
  // Leathered Boots dependency for different loaders, replace "xxxxxxx" with the file ID of the version you need.
  // Use this on Forge:
  implementation fg.deobf("curse.maven:leatheredboots-689785:xxxxxxx") 
  // Use this on Fabric:
  modImplementation "curse.maven:leatheredboots-689785:xxxxxxx"
  // Use this on NeoForge:
  api "curse.maven:leatheredboots-689785:xxxxxxx"
}
```
Finally, if you're on Forge remember to add the following to your `mods.toml`:
```toml
[[dependencies.modid]]
    modId="leatheredboots"
    mandatory=true # Set it to false if Leathered Boots should be an optional dependency
    versionRange="[3.0.0.0,)" # As the time of writing, 3.0.0.0 is the latest version. Versions lower than 3.0.0.0 do not have the API.
    ordering="NONE"
    side="BOTH"
```
If you're on Fabric, add instead the following to your `fabric.mod.json`:
```json
  "depends": {
    "fabricloader": ">=loader_version",
    "fabric": "*",
    "minecraft": "minecraft_version",
    "leatheredboots": "^3.0.0.0"
    "java": ">=17"
  }
```
Alternatively, if Leathered Boots should be an optional dependency, add:
```json
  "depends": {
    "fabricloader": ">=loader_version",
    "fabric": "*",
    "minecraft": "minecraft_version",
    "java": ">=17"
  },
  "suggests": {
    "leatheredboots": "^3.0.0.0"
  }
```
## Other requirements
Not much else is really needed, however, since leathered boots can only be made out of other existing armors, it only make sense that the following 2 points are already covered by you:
* You have your own custom ArmorMaterial(s) for your own custom armor set.
* You have the textures for your armor pieces, both item (in inventory) and armor (wearing on) versions.