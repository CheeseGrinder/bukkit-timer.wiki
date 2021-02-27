```java
import fr.cheeseGrinder.bukkitTimer.Timer;
import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;

public class TestTimer {
    private final Timer timer;

    public TestTimer(JavaPlugin plugin) {
        this.timer = new Timer(plugin);

        // you can also set a default template for formatting the time.
        this.timer = new Timer(plugin, "0.0");
    }

    public void runLoopAsync() {
        // Loop 1 seconds callback was called
        timer.runLoopAsync(20, () -> {
            Bukkit.broadcastMessage("called after 1 seconds");
        });
    }
}
```