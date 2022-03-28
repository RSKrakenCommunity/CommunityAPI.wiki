Welcome to Kraken's Community API

There are two kinds of plugins the Java Plugin and the Kotlin Plugin. The Kotlin plugin allows the developer to write code with the support of kotlin coroutines in mind.

# Creating a Java Plugin:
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
## Access Item Definitions:
```java
ItemDefinition whip = CacheHelper.getItem(4151);
```