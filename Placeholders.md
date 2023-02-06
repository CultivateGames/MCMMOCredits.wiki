All messages are able to parse external PlaceholderAPI placeholders. They will be parsed for the recipient of the message. Below is a table of provided placeholders.
| Name | Type | Description |
| --- | --- | -- |
| ```<sender>``` | Internal | Name of the command executor. |
| ```<sender_credits>``` | Internal | Amount of credits the command executor currently has. |
| ```<sender_uuid>``` | Internal | UUID that the plugin currently has stored for the command executor. |
| ```<sender_redeemed>``` | Internal | Amount of credits the command executor has redeemed. |
| ```<target>``` | Internal | Name of the command target. |
| ```<target_credits>``` | Internal | Amount of credits the command target currently has. |
| ```<skill>``` | Internal | Name of affected mcMMO skill, formatted. Ex. Acrobatics. |
| ```<cap>``` | Internal | Level cap of affected mcMMO skill. |
| ```<amount>``` | Internal | Amount of credits used within a transaction. Works for modify or redeem commands. |
| ```<cap>``` | Command Caption | Level cap of affected mcMMO skill. |
| ```<cap>``` | Command Caption | Level cap of affected mcMMO skill. |
| ```<cap>``` | Command Caption | Level cap of affected mcMMO skill. |
| ```<cap>``` | Command Caption | Level cap of affected mcMMO skill. |
| ```%mcmmocredits_credits%``` | PlaceholderAPI | Returns the amount of mcMMO Credits a user currently has. |
| ```%mcmmocredits_redeemed%``` | PlaceholderAPI | Returns the amount of mcMMO Credits a user has redeemed. |
| ```%mcmmocredits_username%``` | PlaceholderAPI | Returns the username stored for a User. |
| ```%mcmmocredits_uuid%``` | PlaceholderAPI | Returns the UUID stored for a User. |