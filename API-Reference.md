# How to use

```java
import fr.cheeseGrinder.bukkitTimer.Time;
import fr.cheeseGrinder.bukkitTimer.Timer;
import org.bukkit.plugin.Plugin;

public class TestTimer {
    private final Timer timer;

    public TestTimer(Plugin plugin) {
        this.timer = new Timer(plugin);

        // you can also set a default template for formatting the time.
        this.timer = new Timer(plugin, "0.0");
    }

    public runTimer() {
        timer.runSync(5f, Time.SECOND_0_1, (timeLeft) -> {
             Bukkit.broadcastMessage("time left -> " + timeLeft);
        });

        timer.runSync(5f, Time.SECOND_0_2, () -> {
             // Do some stuff
        });

        timer.runSync(5f, Time.SECOND_0_3);

        // You can add a uuid to make timer for specific entity
        timer.runSync(5f, Time.SECOND_0_4, player.getUniqueId(), (timeLeft) -> {
             Bukkit.broadcastMessage("time left -> " + timeLeft);
        });

        timer.runSync(5f, Time.SECOND_0_5, player.getUniqueId(), () -> {
             // Do some stuff
        });

        timer.runSync(5f, Time.SECOND_0_6, player.getUniqueId());
    }

    public runAsyncTimer() {
        timer.runAsync(5f, Time.SECOND_0_7, (timeLeft) -> {
             Bukkit.broadcastMessage("time left -> " + timeLeft);
        });

        // Another way to write a async timer
        timer.runAsync(5f, Time.SECOND_0_8, () -> {
             // Do some stuff
        });

        timer.runAsync(5f, Time.SECOND_0_9);

        // You can add a uuid to make timer for specific entity
        timer.runAsync(5f, Time.SECOND_1_0, player.getUniqueId(), (timeLeft) -> {
             Bukkit.broadcastMessage("time left -> " + timeLeft);
        });

        timer.runAsync(5f, Time.SECOND_0_5, player.getUniqueId(), () -> {
             // Do some stuff
        });

        timer.runAsync(5f, Time.SECOND_0_5, player.getUniqueId());
    }

    public runLaterSync() {
        // After 5 seconds callback was called
        timer.runLaterSync(5, () -> {
             Bukkit.broadcastMessage("called after 5 ticks");
        });
    }

    public runLaterAsync() {
        // After 5 seconds callback was called
        timer.runLaterAsync(5 * 20, () -> {
             Bukkit.broadcastMessage("called after 5 seconds");
        });
    }
}
```