<div align="center">

  ![Alt Text](https://i.imgur.com/0ckQLhU.png)
 ![Alt Text](https://i.imgur.com/F7FXc6M.png)

</div>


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
# Variable Methods (Varbits and ConVars)
```java
import com.rshub.api.variables.VariableHelper;
import com.rshub.api.variables.Variable;
import com.rshub.api.variables.impl.VariableBit;
import com.rshub.api.variables.impl.VariablePlayer;
```
## Registering Variables
VariableBit is Varbit
VariablePlayer is ConVar
```java
VariableHelper.registerVariable("lodestone", "lumbridge", new VariableBit(35));
```
## Using Variables
```java
boolean isUnlocked = VariableHelper.getVariable("lodestone", "lumbridge") == 1;
boolean isUnlocked2 = VariableHelper.getVariableByName("lodestone:lumbridge") == 1;
```
## Finding all variables for a given namespace
```java
Map<String, Variable> lodestoneVars = VariableHelper.getVariables("lodestone");
Variable var = lodestoneVars.get("lumbridge");
boolean isUnlocked3 = var.getValue() == 1;
```
# Item Containers
```java
import com.rshub.api.containers.Inventory;
import com.rshub.api.containers.InventoryHelper;
```
## Listening to changes on an item container
```java
Inventory bankContainer = InventoryHelper.getInventory(95);
        bankContainer.addListener((integer, item, item2) -> {
            //Listen to changes on this item container
            return Unit.INSTANCE;
        });
```

# Widgets
```java
import com.rshub.api.widgets.BankHelper;
import com.rshub.api.widgets.WidgetHelper;
```
## Binding Item Containers to Widgets
```java
Inventory inv = InventoryHelper.getInventory(92);
BindingHelper.bind(BankHelper.getBank(), inv);
```






