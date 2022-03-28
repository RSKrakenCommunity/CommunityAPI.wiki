Welcome to Kraken's Community API

There are two kinds of plugins the Java Plugin and the Kotlin Plugin. The Kotlin plugin allows the developer to write code with the support of kotlin coroutines in mind.

# Creating a Java Plugin
```java

import com.rshub.api.plugin.JavaPlugin;

public class ExampleBot extends JavaPlugin {

    public ExampleBot() {
        super("Example Bot");
    }

    @Override
    protected void onLoad() {
    }

    @Override
    public int onLoop() {
        return super.onLoop();
    }
    
    @Override
    public void onPaint() {
    }
}
```

# RuneScape Cache Methods

The CacheHelper class provides access to different RuneScape 3 definitions. RuneScape definitions provide information about items, objects, NPCs, game state, etc.

```java
import com.rshub.api.definitions.CacheHelper;
```
## Item Definitions
```java
ItemDefinition whip = CacheHelper.getItem(4151);
```
## Npc Definitions
```java
NpcDefinition npc = CacheHelper.getNpc(1);
```
## Object Definitions
```java
ObjectDefinition object = CacheHelper.getObject(1226);
```
## Varbit Definitions
```Java
VarbitDefinition lumbridgeLodstoneUnlocked = CacheHelper.getVarbit(35);
```
## Inventory Definitions (Item Containers)
```java
InventoryDefinition playerInventory = CacheHelper.getInventory(93);
```
## Region Definitions
```Java
RegionDefinition edgeVille = CacheHelper.getRegion(12342);
```
## Finding Varbits Linked to Varps (ConVars)
```java
List<VarbitDefinition> varbits = CacheHelper.findVarbitsFor(4265);
```
# World Methods
```java
import com.rshub.api.world.WorldHelper;
```
## Finding Closest Npc
```java
WorldNpc doris = WorldHelper.closestNpc(npc -> npc.getName().equalsIgnoreCase("Doris"));
```
## Finding Closest Object
```java
WorldObject stove = WorldHelper.closestObject(object -> object.getName().equalsIgnoreCase("Stove"));
```
## Finding Closest Ground Item
```java
WorldItem item = WorldHelper.closestGroundItem(i -> i.getName().equalsIgnoreCase("Abyssal Whip"));
```
## Finding Closest Player
```java
WorldPlayer bob = WorldHelper.closestPlayer(plr -> plr.getPlayer().getName().equalsIgnoreCase("Bob"));
```


