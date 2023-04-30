##### Messages (config.yml)
```yml
# Prefix for all plugin messages.
prefix: '<hover:show_text:''<green><sender>: <sender_credits> Credits''><gold><bold>CREDITS</bold> '
# Output for adding user to database
add-user: <target> has been added to the database!
# Output when no input was provided to command
argument-parse-failure-no-input-was-provided: No input was provided
# Output when invalid boolean was provided to command
argument-parse-failure-boolean: Could not parse boolean from <input>
# Output when value is not inside of an enum for command
argument-parse-failure-enum: '<input> is not one of the following: <acceptableValues>'
# Output when a command flag is unknown
argument-parse-failure-flag-unknown-flag: Unknown flag <flag>
# Output when a duplicate flag is used in a command
argument-parse-failure-flag-duplicate-flag: Duplicate flag <flag>
# Output when a flag is not started properly
argument-parse-failure-flag-no-flag-started: No flag started. Don't know what to do with <input>
# Output when a flag is used but a command argument is missing
argument-parse-failure-flag-missing-argument: Missing argument for <flag>
# Output when an invalid number is provided to command
argument-parse-failure-number: <input> is not a valid number in the range <min> to <max>
# Output when a Player cannot be parsed in a command
argument-parse-failure-player: No player found for input <input>
# Output when an invalid string is provided to command
argument-parse-failure-string: <input> is not a valid string of type <stringMode>
# Outputs the actual argument parsing message
argument-parsing: '<red>Argument Error: <argument_error>'
# Output for /credits balance
balance: <green>You have <sender_credits> MCMMO Credits! You have redeemed <sender_redeemed> Credits.
# Output for /credits balance <user>
balance-other: <green><target> has <target_credits> MCMMO Credits! They have redeemed <target_redeemed> Credits.
# Output when cancelling chat input
cancel-prompt: <red>You have cancelled the current operation.
# Output for general command errors
command-execution: <red>There was an error executing this command!
# Prefix for command names
command-prefix: credits
# Output for /credits add <amount> <player>
credits-add: <green>You have given <amount> Credits to <target>.
# Output for /credits add <amount> <player>
credits-set: <yellow>You have set <target>'s Credits to <amount>.
# Output for /credits add <amount> <player>
credits-take: <red>You have taken <amount> Credits from <target>.
# Receiver output for /credits add <amount> <player>. Disable with --s flag
credits-add-user: <green><amount> Credits have been added to your balance by <sender>. You have <target_credits> Credits.
# Receiver output for /credits set <amount> <player>. Disable with --s flag
credits-set-user: <yellow>Your MCMMO Credit balance has been set to <amount> by <sender>.
# Receiver output for /credits take <amount> <player>. Disable with --s flag
credits-take-user: <red>You had <amount> taken out of your Credit balance by <sender>. You now have <target_credits> Credits.
# Output for successfully editing config via GUI
edit-config: <green>You have changed <gray><setting> <green>to <gray><change>.
# Output for failing to edit config via GUI due to error
edit-config-fail: <red>There was an error while changing settings, operation aborted.
# Prompt for editing config via GUI
edit-config-prompt: <red>Enter the new value for <gray><setting><red>, or type 'cancel' to abort.
# Output for invalid leaderboard page, or when leaderboard is disabled.
invalid-leaderboard: <#FF253C>This leaderboard page is invalid or not enabled!
# Output for command error where sender is invalid
invalid-sender: '<red>Invalid command sender! You must be of type: <gray><correct_sender>'
# Output for command error where command is typed incorrectly
invalid-syntax: '<red>Invalid syntax! Correct syntax: <gray><correct_syntax>'
# Entry formatting for /credits top <page> command.
leaderboard-entry: '<rank>. <green><target>: <white><target_credits>'
# Title formatting for /credits top <page> command.
leaderboard-title: <#FF253C>MCMMO Credits Leaderboard
# Output sent to player when they join the server.
login-message: <hover:show_text:'<green>You have <sender_credits> MCMMO Credits!'><yellow>Hover to see your MCMMO Credit balance!
# Output when a redemption fails because a player's mcMMO profile is not loaded
mcmmo-profile-fail: The mcMMO Profile for <target> is not loaded! Aborting operation...
# Output when a redemption is cancelled from a skill's cap level being exceeded
mcmmo-skill-cap: <red>You cannot redeem this many MCMMO Credits into <skill>, due to the Level Cap (<cap>).
# Output when a player has no permission to execute a command
no-permission: '<hover:show_text:''<red>Required permission: <permission>''><red>You do not have permission to do this!'
# Output when a player does not have enough credits for an operation
not-enough-credits: <red>You do not have enough MCMMO Credits to do this!
# Output when a player does not exist in our data
player-unknown: <red>This player does not exist in our database!
# Output for /credits redeem <skill> <amount> [player] [--s]
redeem: <green>Redemption Successful! You have redeemed <amount> Credits into <skill>. You have <target_credits> Credits remaining.
# Prompt for redeeming credits via GUI.
redeem-prompt: <gray>How many credits would you like to redeem into <green><skill>? <gray>You have <green><sender_credits> Credits available.
# Output for /credits redeem <amount> <skill> <user>
redeem-sudo: <green>Redemption Successful! You have redeemed <amount> Credits into <skill> for <target>. They have <target_credits> Credits remaining.
# Receiver output for /credits redeem <amount> <skill> <user>. Disable with --s flag.
redeem-sudo-user: <green>Redemption Successful! <sender> has redeemed <amount> Credits into <skill> for you! You have <target_credits> Credits remaining.
# Output when reloading configuration files.
reload: <green>The configuration file has been reloaded.
```
##### Settings (config.yml)
```yml
settings:
  # If a message should be sent to console when a user is added to the database.
  add-user-message: true
  # If bstats is enabled.
  bstats-metrics-enabled: true
  # If debug is enabled. Currently limited in capability.
  debug: false
  # If the leaderboard via /credits top is enabled.
  leaderboard-enabled: false
  # Page size of the leaderboard.
  leaderboard-page-size: 10
  # If the plugin should send a login message to the user on join.
  send-login-message: true
  # If tab completion of players should be used. Server must be restarted to apply changes.
  user-tab-complete: true
  # Database settings. If type is not MySQL, all other options are ignored.
  database:
    # Database type. Options: SQLITE, H2, MYSQL
    type: SQLITE
    # MYSQL connection properties
    host: 127.0.0.1
    name: database
    user: root
    password: passw0rd+
    port: 3306
    ssl: true
#Data Converter settings.
converter:
  # If the converter is enabled. Should be disabled after running once to avoid running the converter multiple times.
  enabled: false
  # Converter type. Available types: INTERNAL_SQLITE, INTERNAL_H2, INTERNAL_MYSQL, EXTERNAL_MORPH, EXTERNAL_GRM, EXTERNAL_CSV
  type: INTERNAL_SQLITE
  # Internal Conversion Database Properties. Ignored if type is not INTERNAL_MYSQL.
  internal:
    properties:
      type: SQLITE
      host: 127.0.0.1
      name: database
      user: root
      password: passw0rd+
      port: 3306
      ssl: true
```


There are two configuration files generated by default, config.yml and menus.yml.
* They support being reloaded. They are reloaded using /credits reload.
* All messages support MiniMessage and PlaceholderAPI parsing. 

MiniMessage Info: https://docs.adventure.kyori.net/minimessage/index.html