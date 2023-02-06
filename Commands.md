Refer to the following table for command information.

```<> = required argument, [] = optional argument, Command Alias: /mcmmocredits```
| Command | Permission | Description |
| --- | --- | --- |
| ```/credits balance``` | mcmmocredits.balance.self | Allows the user to check statistics (balance, redeemed). |
| ```/credits balance <player>``` | mcmmocredits.balance.other | Allows the user to check the statistics of someone else. |
| ```/credits add/set/take <amount>``` | mcmmocredits.modify.self |  Allows a user to modify their own credit balance. |
| ```/credits add/set/take <amount> <player> [--s]``` | mcmmocredits.modify.other | Allows a user to modify someone else's balance. |
| ```/credits redeem <skill> <amount>``` | mcmmocredits.redeem.self | Allows a user to redeem credits for MCMMO Skill levels. |
| ```/credits redeem <skill> <amount> <player> [--s]``` | mcmmocredits.redeem.other | Allows a user to sudo a credit redemption for someone else. |
| ```/credits menu main``` | mcmmocredits.menu.main | Allows user to open the Main Menu. |
| ```/credits menu config``` | mcmmocredits.menu.config | Allows user to open the Configuration Menu. |
| ```/credits menu redeem``` | mcmmocredits.menu.redeem | Allows user to open the Redeem Menu. |
| ```/credits reload``` | mcmmocredits.admin.reload | Reloads the configuration files with any changes applied. |
### Silence Command Flag
Adding ```--s``` to the end of a command will make it silent where eligible, meaning only the sender of the command will receive feedback from execution. The recipient/target of the command will not see any messaging when this flag is used. It requires no additional permission.