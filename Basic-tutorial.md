This tutorial will explain you how to use basic API functions of the plugin.

# 1. Download
Download the latest plugin version from SpigotMC.

# 2. Check if the plugin is enabled
To use the API you must make sure that plugin is enabled before you access its API. You can add softdepend/depend in your plugins plugin.yml, and check if the plugin is enabled in onEnable() function.

```yaml
softdepend: [SimpleHolograms]
```

If you use depend instead of softdepend, users will see an error in console on startup if SimpleHolograms isn't enabled.

Example how to check if the plugin is enabled (if the plugin is required).

```java
@Override
public void onEnable() {
	if (!Bukkit.getPluginManager().isPluginEnabled("SimpleHolograms")) {
		getLogger().severe("*** SimpleHolograms isn't enabled, disabling plugin! ***");
		this.setEnabled(false);
		return;
	}
	// ...
}
```
How to check if the plugin is enabled but not required.
```java
public void onEnable() {
       useSimpleHolograms = Bukkit.getPluginManager().isPluginEnabled("SimpleHolograms")
	// ...
}
```