## Implementation
Want to implement Halloween Mood in your own mod? You can do it by adding the following to your `build.gradle`:

```gradle
repositories {

     maven { url "https://cursemaven.com" }


}


dependencies {
    implementation fg.deobf("curse.maven:687184:VERSIONID") 
}
```
The VERSIONID can be found in the [CurseForge page](https://www.curseforge.com/minecraft/mc-mods/halloween-mood/files) of the mod.


## Exemple
If you want to do something when the player is in the Halloween Difficulty :

```java
@Mod.EventBusSubscriber(modid = "YOURMODID")
public class Events {

    @SubscribeEvent
    public static void TickEvent(TickEvent.PlayerTickEvent event) {

        Player player = event.player;
        Level level = player.getLevel();
        BlockPos pos = player.blockPosition();
        LevelDifficulty difficulty = level.getCapability(LevelDifficultyProvider.LEVEL_DIFFICULTY).orElseThrow(() -> new IllegalStateException("Damn! An Error ?! This is Spooky !!"));


       if (level.getCapability(LevelDifficultyProvider.LEVEL_DIFFICULTY).isPresent()) {
           if (difficulty.isHalloween()) {

          //Your Stuff

        }
    }
}
```