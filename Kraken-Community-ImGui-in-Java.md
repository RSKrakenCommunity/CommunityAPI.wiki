<div align="center">

  ![Alt Text](https://i.imgur.com/0ckQLhU.png)
 ![Alt Text](https://i.imgur.com/F7FXc6M.png)

</div>

# User Interface Wrapper for Krakens ImGui UI

ImGui module requires Java 8

## Setting up for UI
```java
import com.rshub.api.plugin.JavaPlugin;
import com.rshub.imgui.nodes.pane.panes.VerticalPane;

public class ImGuiExample extends JavaPlugin {

    public ImGuiExample() {
        super("ImGui Example");
    }

    @Override
    public int onLoop() {
        return super.onLoop();
    }

    private VerticalPane vpane = new VerticalPane();
    
    @Override
    protected void onLoad() {
        
    }

    @Override
    public void onPaint() {
        vpane.getSkin().paint();
    }
}
```
# Button
```java
import com.rshub.imgui.nodes.button.Button;
```
## Creating the button
```java
Button button = new Button("Click me!");
vpane.add(button);
```
## Dynamically Updating Button Text
```java
Button button = new Button("Click me!");
SimpleStringProperty btnText = new SimpleStringProperty();
button.getLabelProperty().bind(btnText);
btnText.set("Better Click me!");
```
## Setting the buttons' action
```java
Button button = new Button("Click me!");
button.setOnAction(() -> {
     Debug.log("Clicked me!");
     return Unit.INSTANCE;
});
```
# Label
```java
import com.rshub.imgui.nodes.label.Label;
```
## Dynamically Updating Label Text
```java
Label label = new Label("XP Gained: 0");
SimpleIntegerProperty xp = new SimpleIntegerProperty();
label.getLabelProperty().bind(Bindings.createStringBinding(() -> "XP Gained: " + xp.get(), xp));
xp.set(xp.get() + 1000);
```
# Tab Pane
```java
import com.rshub.imgui.nodes.tabs.Tab;
import com.rshub.imgui.nodes.tabs.TabPane;
```
## Create Tab
```java
TabPane tp = new TabPane("Debug Tabs");
Tab tab = new Tab("Player");
tp.addTab(tab);
vpane.add(tp);
```
## Populating Tab with content
```java
VerticalPane playerTabContent = new VerticalPane();
playerTabContent.add(new Label("Player name: Bob"));
tab.setContent(playerTabContent);
```
# Input Fields
```java
import com.rshub.imgui.nodes.inputs.integer.IntegerInput;
import com.rshub.imgui.nodes.inputs.text.PasswordField;
import com.rshub.imgui.nodes.inputs.text.TextField;
```
## Integer Input Field
```java
IntegerInput ii = new IntegerInput("Enter Item Id");
SimpleIntegerProperty value = new SimpleIntegerProperty();
ii.getInput().bind(value);
value.set(50);
```
## Text Field
```java
TextField textf = new TextField("Enter name", 50);
SimpleStringProperty text = new SimpleStringProperty();
textf.getInput().bind(text);
text.set("Hello, World");
```
## Password Field
```java
PasswordField passf = new PasswordField("Enter Password");
SimpleStringProperty text = new SimpleStringProperty();
passf.getInput().bind(text);
text.set("Hello, World");
```
# Checkbox
```java
import com.rshub.imgui.nodes.checkbox.Checkbox;
```
## Checkbox Creation
```java
Checkbox box = new Checkbox("Collect Spirits");
SimpleBooleanProperty value = new SimpleBooleanProperty();
box.getInput().bind(value);
value.set(true);
```

