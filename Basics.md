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

# 3. Using API

Creating the hologram:
```java
List<String> lines = ... // List of lines
Location location = ... //  Bukkit Location object

SimpleHologramsAPI.createHologram(
    "Hologram Name", // Name of hologram used when deleting hologram or adding viewers
    10, // From how far hologram can be seen (blocks)
    location, //  Where should the hologram be
    lines // List<String> of hologram lines
);
```

And that's how you create a hologram, pretty simple, now you just need to add all the viewers to see the hologram.

```java
List<Player> viewers = ... // List of players < new ArrayList<>(Bukkit.getOnlinePlayers()) >

SimpleHologramsAPI.registerViewers("Hologram Name", viewers); // you can provide the list or 
SimpleHologramsAPI.registerViewers("Hologram Name", viewer1, viewer2, viewer3...); // you can add each viewer manually.
```
Go to the [advanced tutorial](Editing,-Removing-holograms) (editing and removing holograms)