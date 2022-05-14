# Creating a module
To create a new module, create a class that extends `me.dustin.feature.mod.core.Feature`

To mark the module, use the annotation `Manifest` in `me.dustin.feature.mod.core.Feature`
By default, only two values are needed in the annotation. 
1. `Category`: The category of the module
2. `Description`: The description of the module

There are also optional values you can set

3. `Key`: The keybind of the module. use GLFW.GLFW_KEY_key_name.
4. `Name`: The name of the module. If not set, it will be automatically set to the name of the class
5. `Enabled`: Whether or not the module is enabled by default

Your code should look something like this
```
import me.dustin.jex.feature.mod.core.Feature;
import org.lwjgl.glfw.GLFW;

@Feature.Manifest(name = "Example", category = Feature.Category.MISC, description = "Example", key = GLFW.GLFW_KEY_K)
public class ExampleFeature extends Feature {

}
```

## Adding Options
Jex Options are very simple and easy to use. To create one, use the `me.dustin.jex.feature.option.annotate.Op` above a field.
To create an option inside of another option use `me.dustin.jex.feature.option.annotate.ChildOp` and set the `parent` value to the name of the parent. 

Here are some examples
```
import me.dustin.jex.feature.mod.core.Feature;
import me.dustin.jex.feature.option.annotate.Op;
import me.dustin.jex.feature.option.annotate.OpChild;
import org.lwjgl.glfw.GLFW;

//if you don't specify name, it will just use the name of the class
@Feature.Manifest(name = "Example", category = Feature.Category.MISC, description = "Example", key = GLFW.GLFW_KEY_K)
public class ExampleFeature extends Feature {

    @Op(name = "Example Boolean")
    public boolean exampleBoolean;
    @OpChild(name = "Example Boolean Child", parent = "Example Boolean")
    public boolean exampleBooleanChild;
    @Op(name = "Example Float", min = 1, max = 5, inc = 0.5f)
    public float exampleFloat;
    @Op(name = "Example Int", min = 5, max = 20, inc = 5)
    public int exampleInt;
    @Op(name = "Example Mode", all = {"One", "Two"})
    public String exampleMode = "One";
}
```
## Adding Events
To add events, you use the `me.dustin.events.core.annotate.EventPointer` above a `me.dustin.events.core.EventListener` field, using the event class as the type parameter. You can find all events [here](https://github.com/DustinRepo/JexClient/tree/main/src/main/java/me/dustin/jex/event). 

You can also use filters, to make the code cleaner for some events by only passing in a PRE event, or a packet event with a specific packet for example. You can find all filters [here](https://github.com/DustinRepo/JexClient/tree/main/src/main/java/me/dustin/jex/event/filters)

Here is an example:
```
import me.dustin.events.core.EventListener;
import me.dustin.events.core.annotate.EventPointer;
import me.dustin.example.ExamplePlugin;
import me.dustin.example.gui.ExampleScreen;
import me.dustin.jex.event.filters.KeyPressFilter;
import me.dustin.jex.event.misc.EventJoinWorld;
import me.dustin.jex.event.misc.EventKeyPressed;
import me.dustin.jex.feature.mod.core.Feature;
import me.dustin.jex.feature.option.annotate.Op;
import me.dustin.jex.feature.option.annotate.OpChild;
import me.dustin.jex.helper.misc.Wrapper;
import org.lwjgl.glfw.GLFW;

//if you don't specify name, it will just use the name of the class
@Feature.Manifest(name = "Example", category = Feature.Category.MISC, description = "Example", key = GLFW.GLFW_KEY_K)
public class ExampleFeature extends Feature {

    @Op(name = "Example Boolean")
    public boolean exampleBoolean;
    @OpChild(name = "Example Boolean Child", parent = "Example Boolean")
    public boolean exampleBooleanChild;
    @Op(name = "Example Float", min = 1, max = 5, inc = 0.5f)
    public float exampleFloat;
    @Op(name = "Example Int", min = 5, max = 20, inc = 5)
    public int exampleInt;
    @Op(name = "Example Mode", all = {"One", "Two"})
    public String exampleMode = "One";

    @EventPointer
    private final EventListener<EventJoinWorld> eventJoinWorldEventListener = new EventListener<>(eventJoinWorld -> {
        ExamplePlugin.getLogger().info("Hello world!");
    });

    @EventPointer
    private final EventListener<EventKeyPressed> eventKeyPressedEventListener = new EventListener<>(eventKeyPressed -> {
        Wrapper.INSTANCE.getMinecraft().setScreen(new ExampleScreen());
    }, new KeyPressFilter(EventKeyPressed.PressType.IN_GAME, GLFW.GLFW_KEY_P));
}
```