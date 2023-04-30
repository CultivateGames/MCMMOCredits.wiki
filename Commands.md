```<> = required argument, [] = optional argument```
* **/credits balance [player]:** Allows user to check credit balance and amount of credits redeemed of themselves or another user.
* **/credits redeem <skill> <amount> [player] [--s]:** Allows user to redeem credits for MCMMO Skill levels. Usable on themselves or another user.
* **/credits menu [main|config|redeem]:** Allows a user to open a menu. If no argument is provided, the Main Menu will open.
* **/credits add|set|take <amount> [player] [--s]:** Allows user to modify credit balance of themselves or another user.
* **/credits reload:** Allows reloading of configuration files. Does not apply Database or Data Converter options, these require a server restart.
* **/credits top <page>:** Shows users who have the most credits. Configurable, and disabled by default due to it's "competitive" nature.

Adding ```--s``` to the end of a command will make it silent where eligible, meaning only the sender of the command will receive feedback from execution. The recipient/target of the command will not see any messaging when this flag is used. It requires no additional permission.

### Permissions
No permissions are assigned by default.
* **mcmmocredits.balance.self**: allows use of /credits balance.
* **mcmmocredits.balance.other**: allows use of /credits balance [player].
* **mcmmocredits.redeem.self**: allows use of /credits redeem <skill> <amount>.
* **mcmmocredits.redeem.other**: allows use of /credits redeem <skill> <amount> [player] [--s].
* **mcmmocredits.menu**: required for any menu usage.
* **mcmmocredits.menu.main**: allows use of /credits menu main. Must be used in conjunction with "mcmmocredits.menu".
* **mcmmocredits.menu.config**: allows use of /credits menu config. Must be used in conjunction with "mcmmocredits.menu".
* **mcmmocredits.menu.redeem**: allows use of /credits menu redeem. Must be used in conjunction with "mcmmocredits.menu".
* **mcmmocredits.modify.self**: allows use of /credits add|set|take <amount>.
* **mcmmocredits.modify.other**: allows use of /credits add|set|take <amount> [player] [--s].
* **mcmmocredits.leaderboard**: allows use of /credits top <page>.
* **mcmmocredits.admin**: allows use of /credits reload.