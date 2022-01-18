Aureycore Foundation provides its own implementation of JavaPlugin as a starting point to utilize its features in your plugin.

## AManagedPlugin
You can extend AManagedPlugin similar to how you would extend JavaPlugin:
```java
public class SampleManagedPlugin extends AManagedPlugin {
    @Override
    protected void onPluginEnable() throws InvalidConfigurationException {
        // here you can set your managers, register your listeners, and add your command executors
        setDatabaseManager(new MongoDBDatabaseManager<>(this));
        addManager(new PlayerDataManager(this));

        registerListener(new PlayerListener());

        addACommandExecutor(new SampleCommandExecutor(), "sample-commands");
    }

    @Override
    protected void onPostEnable() {
        // here you can disable debug logging (for releases)
        setDebugLogging(false);
    }

    @Override
    protected void onPluginDisable() {
        // here you can do some plugin-wide cleanup
    }
```

--- under construction ---