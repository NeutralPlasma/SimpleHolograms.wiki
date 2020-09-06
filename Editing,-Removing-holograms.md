# Edit the hologram

Adding a line to the hologram:
```java
Hologram hologram = SimpleHologramsAPI.getHologram("Hologram Name"); // first you need to get hologram
hologram.addLine("Line added"); // you add line to hologram
hologram.refresh(); // after you add all the lines you want you refresh the hologram
```

Removing a line from the hologram:
```java
Hologram hologram = SimpleHologramsAPI.getHologram("Hologram Name"); // first you need to get hologram
hologram.removeLine(1); // you specify the position on hologram from 0 to all lines
hologram.refresh(); // after you remove all the lines you want you refresh the hologram.
```

Changing view distance
```java
Hologram hologram = SimpleHologramsAPI.getHologram("Hologram Name"); // first you need to get hologram
hologram.updateRange(20); //  number is range of blocks
hologram.refresh();
```

Changing location:
```java
Location location = ... // Bukkit location object.
Hologram hologram = SimpleHologramsAPI.getHologram("Hologram Name"); // first you need to get hologram
hologram.setLocation(location);
hologram.refresh();
```