# Importing

An example plugin is located here: https://github.com/CultivateGames/MCMMOCreditsExample

As of v0.3.2, the plugin is available via Maven Central. You can import the plugin with the following examples:

Gradle (Kotlin):
```kotlin
repositories {
    mavenCentral()
}

dependencies {
    compileOnly("games.cultivate:MCMMOCredits:0.3.3")
}
```
Maven:
```xml
<dependency>
    <groupId>games.cultivate</groupId>
    <artifactId>MCMMOCredits</artifactId>
    <version>0.3.3</version>
    <scope>provided</scope>
</dependency>
```
# Events
Currently, the API is limited to Events.

Developers can call a credit transaction (add/set/take credits) via the [CreditTransactionEvent](https://github.com/CultivateGames/MCMMOCredits/blob/master/src/main/java/games/cultivate/mcmmocredits/events/CreditTransactionEvent.java). An example (from MCMMOCreditsExample):
```java
    @EventHandler(priority = EventPriority.HIGHEST, ignoreCancelled = true)
    public void onBlockBreak(final BlockBreakEvent e) {
        Player player = e.getPlayer();
        List<Material> list = this.config.getMaterials("blocks");
        if (player.hasPermission("mcmmocredits.example.break") && list.contains(e.getBlock().getType())) {
            Bukkit.getPluginManager().callEvent(new CreditTransactionEvent(player, CreditOperation.ADD, 1, true));
        }
    }
```

Developers can call a credit redemption (take credits, add them to MCMMO skill) via [CreditRedemptionEvent](https://github.com/CultivateGames/MCMMOCredits/blob/master/src/main/java/games/cultivate/mcmmocredits/events/CreditRedemptionEvent.java). Below is a simple example where 10 credits are silently redeemed into the Herbalism skill for the user automatically on join.

If you need to call this event, MCMMO will have to be available as a dependency to the plugin in order to pass in the skill.
```java
    @EventHandler(priority = EventPriority.HIGHEST, ignoreCancelled = true)
    public void onPlayerJoin(final PlayerJoinEvent e) {
        Bukkit.getPluginManager().callEvent(new CreditRedemptionEvent(e.getPlayer(), PrimarySkillType.HERBALISM, 10, true));
    }
```
You can see how the plugin calls these events in the [Listeners](https://github.com/CultivateGames/MCMMOCredits/blob/master/src/main/java/games/cultivate/mcmmocredits/util/Listeners.java) class.

The events can be listened to directly, but they are immutable and cannot be cancelled.