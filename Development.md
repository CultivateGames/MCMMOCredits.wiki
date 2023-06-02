# Importing
An example plugin is located [here.](https://github.com/CultivateGames/MCMMOCreditsExample) As of v0.3.2, the plugin is available via Maven Central. You can import the plugin as shown below:

Gradle (Kotlin):
```kotlin
repositories {
    mavenCentral()
}

dependencies {
    compileOnly("games.cultivate:MCMMOCredits:0.3.9")
}
```
Maven:
```xml
<dependency>
    <groupId>games.cultivate</groupId>
    <artifactId>MCMMOCredits</artifactId>
    <version>0.3.9</version>
    <scope>provided</scope>
</dependency>
```
# Getting/Modifying Credit Balance
Interacting with the credit balance of a player can be done by obtaining an instance of the [MCMMOCreditsAPI](https://github.com/CultivateGames/MCMMOCredits/blob/master/src/main/java/games/cultivate/mcmmocredits/MCMMOCreditsAPI.java), and calling the methods it provides. 

Calling the API does not trigger the CreditTransactionEvent, meaning this will only update values in the plugin's database, and nothing else. It will not run validation or send feedback to the player. All of the methods return a boolean indicating if the modification was successful.
```java
MCMMOCreditsAPI api = MCMMOCredits.getAPI();
boolean status = api.addCredits(new UUID(0, 0), 100);
```
There are four methods to call on the API:
* getCredits(UUID): Returns the credit balance of the player with the provided UUID, or 0 if they do not exist.
* addCredits(UUID, int): Adds the specified amount of credits to the player with the provided UUID.
* setCredits(UUID, int): Sets the credit balance of the player with the provided UUID to the specified amount.
* takeCredits(UUID, int): Takes the specified amount of credits away from the player with the provided UUID.

## Events
The plugin fires one event, which is the [CreditTransactionEvent](https://github.com/CultivateGames/MCMMOCredits/blob/master/src/main/java/games/cultivate/mcmmocredits/events/CreditTransactionEvent.java).

Starting with v0.3.9 (and potentially before that), the Transaction/Event system is not exposed for developer use, as creation of a [Transaction](https://github.com/CultivateGames/MCMMOCredits/blob/master/src/main/java/games/cultivate/mcmmocredits/transaction/Transaction.java) requires
custom user types. This will likely change in the near future, however the way in which that will be implemented is still undecided.