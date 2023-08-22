# Importing
As of v0.3.2, the plugin is available via Maven Central. You can import the plugin as shown below.

Additionally, an example plugin is located [here.](https://github.com/CultivateGames/MCMMOCreditsExample) 

Gradle (Kotlin):
```kotlin
repositories {
    mavenCentral()
}

dependencies {
    compileOnly("games.cultivate:MCMMOCredits:0.4.4")
}
```
Maven:
```xml
<dependency>
    <groupId>games.cultivate</groupId>
    <artifactId>MCMMOCredits</artifactId>
    <version>0.4.4</version>
    <scope>provided</scope>
</dependency>
```
# Credit Balance Modification
Interacting with the credit balance of a player can be done by obtaining an instance of the [MCMMOCreditsAPI](https://github.com/CultivateGames/MCMMOCredits/blob/master/src/main/java/games/cultivate/mcmmocredits/MCMMOCreditsAPI.java), and calling the methods it provides. Read the provided source for more info. Some basic usage is below:
```java
MCMMOCreditsAPI api = MCMMOCredits.getAPI();
boolean status = api.addCredits(new UUID(0, 0), 100);
CompletableFuture<Boolean> asyncStatus = api.addCreditsAsync(new UUID(0,0), 100);
```
**All API methods DO NOT trigger the CreditTransactionEvent.** They will not provide feedback and will only perform basic data validation. Executing Transactions is the suggested way of interacting with the API, shown below.

To emulate what occurs when a command is ran (ex. /credits add 100), you will want to build and call a [Transaction](https://github.com/CultivateGames/MCMMOCredits/blob/master/src/main/java/games/cultivate/mcmmocredits/transaction/Transaction.java), and an accompanying [CreditTransactionEvent](https://github.com/CultivateGames/MCMMOCredits/blob/master/src/main/java/games/cultivate/mcmmocredits/events/CreditTransactionEvent.java).

# Transactions and Events
Credit Transactions are used to modify player's credit balances, and MCMMO skill levels. It is recommended that 3rd parties use a [builder](https://github.com/CultivateGames/MCMMOCredits/blob/master/src/main/java/games/cultivate/mcmmocredits/transaction/TransactionBuilder.java) to create them. The API provides methods to get User objects as needed to build a Transaction.

```java
Optional<User> user = api.getUser(new UUID(0, 0));
CompletableFuture<Optional<User>> asyncUser = api.getUserAsync(new UUID(0, 0));
//If you do not want to pass a user!
CommandExecutor console = Console.INSTANCE;
```

The plugin fires one event, which is the [CreditTransactionEvent](https://github.com/CultivateGames/MCMMOCredits/blob/master/src/main/java/games/cultivate/mcmmocredits/events/CreditTransactionEvent.java). The event is cancellable, and (mostly) immutable. This event must be called after building a transaction, so that it can be properly processed by the plugin.

An example of this system can be found [here.](https://github.com/CultivateGames/MCMMOCreditsExample)

# Known Limitations
As of v0.4.4:
* CreditTransactionEvent is not lightweight. If you plan to call many CreditTransactionEvents (ex. giving/redeeming credits on block break frequently), you will see a small performance impact. This is especially true for Redeem Transactions, as redemption calls a MCMMO profile save to ensure the result is flushed. In these scenarios, you should group transactions together into one transaction, or queue them to run in the background periodically.
* API methods do not do full validation. If you are in a scenario in which you are not sure of the validity of a credit modification, you should use the event system to handle validation.
* API methods do not cover all transaction types. The event system covers all transaction types by default, while the API methods only cover ADD,SET,TAKE transactions. This may be resolved in a future version.
* The PAY transaction type does not have a PAYALL counterpart, or a cooldown mechanism. This will likely be resolved in a future version, but as of right now the PAY transaction type is limited in scope. It can also be spammed without recourse.
* No API access to the chat prompt redeem method found in /credits menu. There is no API equivalent to a chat-based credit redemption. This **may** be implemented in future versions if it can be done safely.