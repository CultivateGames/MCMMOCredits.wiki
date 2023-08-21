`<> = required argument, [] = optional argument`
* `/credits balance [player]` - Allows user to check credit balance and amount of credits redeemed of themselves or another user.
* `/credits add|set|take <amount> [player] [--s]` - Allows user to modify credit balance of themselves or another user.
* `/credits addall|setall|takeall <amount>` - Allows user to modify credit balances for all online users. 
* `/credits redeem <amount> <skill> [player] [--s]` - Allows user to redeem credits for MCMMO Skill levels. Usable on themselves or another user.
* `/credits pay <amount> <player>` - Allows user to pay another user credits.
* `/credits menu [main|config|redeem]` - Allows a user to open a menu.
* `/credits top <page>`- Shows users who have the most credits. Configurable, and disabled by default due to it's "competitive" nature.
* `/credits reload` - Allows reloading of configuration files. Does not apply Database or Data Converter options, these require a server restart.

Adding ```--s``` to the end of a command where applicable will make it silent, meaning only the sender of the command will receive feedback from execution. The target of the command will not see any messaging when this flag is used. It requires no additional permission.

# Permissions
No permissions are assigned by default.
* **mcmmocredits.balance.self**: allows use of `/credits balance`.
* **mcmmocredits.balance.other**: allows use of `/credits balance [player]`.
* **mcmmocredits.redeem.self**: allows use of `/credits redeem <amount> <skill>`.
* **mcmmocredits.redeem.other**: allows use of `/credits redeem <amount> <skill> [player] [--s]`.
* **mcmmocredits.redeem.all**: allows use of `/credits redeemall <amount> <skill>`.
* **mcmmocredits.redeem.menu**: allows use of `/credits menu`.
* **mcmmocredits.modify.self**: allows use of `/credits add|set|take <amount>`.
* **mcmmocredits.modify.other**: allows use of `/credits add|set|take <amount> [player] [--s]`.
* **mcmmocredits.modify.all**: allows use of `/credits addall|setall|takeall <amount>`.
* **mcmmocredits.leaderboard**: allows use of `/credits top <page>` (if enabled in config).
* **mcmmocredits.pay**: allows use of `/credits pay <amount> <player>`.
* **mcmmocredits.admin**: allows use of `/credits reload`.