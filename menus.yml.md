**menus.yml** is responsible for all menu configuration. 
* Config sections are broken down by menu type (config, main, redeem). 
* Each menu has customizable menu properties and items. 
* All options can be reloaded via /credits reload. All item names and lores support full message parsing. 
* Placeholders within names and lores will update every 20 ticks. Inventory titles do not update.
## Main Menu
* Command: /credits menu main
* The "redeem" and "config" items are meant to navigate to /credits menu redeem and /credits menu config. While their commands can be changed, it is not suggested to do so.
* In the Main Menu, if a user does not have permission for the underlying menu, the item is hidden. The default configuration may look strange due to this.
```yml
# Menu type
main:
  # Inventory title of the menu. Does not update.
  title: <#ff253c><bold>MCMMO Credits
  # Menu size. Must be divisible by 9 (9, 18, 27, 36, 45, 54)
  slots: 54
  # If the menu has a filler/border item. Configured using "items.fill".
  fill: false
  # If the menu has a navigation item. Configured using "items.navigation".
  navigation: false
  # Items section
  items:
    redeem:
      # Name of the item.
      name: <green>Redeem MCMMO Credits!
      # Lore of the item. Supports multiple lines.
      lore:
      - <gray>Left Click to redeem Credits!
      # Slot of the item. Must be less than the size of the menu. 0 based.
      slot: 15
      # Type of the item.
      material: EMERALD
      # amount of the item stack.
      amount: 1
      # Base64 texture string of the item. If this is used, a skull will attempt to be parsed regardless of material option.
      texture: ''
      # if the item should glow via hidden enchantment.
      glow: false
      # Command to use for navigation.
      command: credits menu redeem
    config:
      # Item properties
      name: <#FF253C>Edit Config
      lore:
      - <gray>Left Click to edit config!
      slot: 11
      material: DIAMOND
      amount: 1
      texture: ''
      glow: false
      # Command to use for navigation.
      command: credits menu config
    # Item shown for filler/border items if enabled.
    fill:
      # Item properties
      name: ''
      lore: []
      slot: 0
      material: BLACK_STAINED_GLASS_PANE
      amount: 1
      texture: ''
      glow: false
    # Item shown for navigation if enabled.
    navigation:
      # Item properties
      name: <red>Previous Menu
      lore:
      - <gray>Left Click to go back!
      slot: 49
      material: COMPASS
      amount: 1
      texture: ''
      glow: false
      # Command to use for navigation.
      command: credits menu main
```
## Config Menu
* Command: /credits menu config
* The "messages" and "settings" items will ignore the name and slot options. These are auto-generated via the node path of the option being changed.
* When an option is clicked in the menu, it will allow the user to edit the config option indicated in the item's name. Raw input will be saved to the config. Validity of the output is not checked, and editing via file is the preferred method.
```yml
# Menu type
config:
  # Menu Properties
  title: <dark_gray>Edit Your Configuration...
  slots: 54
  fill: false
  navigation: false
  items:
    # Item shown for each setting that can be changed via menu.
    settings:
      # Item Properties. Name and slot are ignored here.
      name: ''
      lore:
      - <gray>Click here to edit this config option!
      slot: -1
      material: REDSTONE
      amount: 1
      texture: ''
      glow: false
    # Item shown for each message that can be changed via menu.
    messages:
      # Item properties. Name and slot are ignored here.
      name: ''
      lore:
      - <gray>Click here to edit this config option!
      slot: -1
      material: WRITABLE_BOOK
      amount: 1
      texture: ''
      glow: false
    # Item shown for filler/border items if enabled.
    fill:
      # Item properties
      name: ''
      lore: []
      slot: 0
      material: BLACK_STAINED_GLASS_PANE
      amount: 1
      texture: ''
      glow: false
    # Item shown for navigation if enabled.
    navigation:
      # Item properties
      name: <red>Previous Menu
      lore:
      - <gray>Left Click to go back!
      slot: 49
      material: COMPASS
      amount: 1
      texture: ''
      glow: false
      # Command to use for navigation.
      command: credits menu main
```
## Redeem Menu
* Command: /credits menu redeem
* Each item is mapped to a MCMMO skill. Left clicking the button will allow you to redeem credits into the skill via chat.
```yml
# Menu type
redeem:
  # Menu Properties
  title: <dark_gray>Redeem Your Credits...
  slots: 45
  fill: false
  navigation: false
  items:
    # Item mapped to Repair MCMMO skill. If clicked, a user will redeem credits into the Repair skill.
    repair:
      # Item properties
      name: <yellow>Repair
      lore:
      - <yellow><sender>, click here to redeem!
      slot: 20
      material: ANVIL
      amount: 1
      texture: ''
      glow: false
    herbalism:
      name: <yellow>Herbalism
      lore:
      - <yellow><sender>, click here to redeem!
      slot: 16
      material: SUGAR_CANE
      amount: 1
      texture: ''
      glow: false
    fishing:
      name: <yellow>Fishing
      lore:
      - <yellow><sender>, click here to redeem!
      slot: 15
      material: FISHING_ROD
      amount: 1
      texture: ''
      glow: false
    axes:
      name: <yellow>Axes
      lore:
      - <yellow><sender>, click here to redeem!
      slot: 13
      material: NETHERITE_AXE
      amount: 1
      texture: ''
      glow: false
    swords:
      name: <yellow>Swords
      lore:
      - <yellow><sender>, click here to redeem!
      slot: 21
      material: NETHERITE_SWORD
      amount: 1
      texture: ''
      glow: false
    alchemy:
      name: <yellow>Alchemy
      lore:
      - <yellow><sender>, click here to redeem!
      slot: 11
      material: BREWING_STAND
      amount: 1
      texture: ''
      glow: false
    mining:
      name: <yellow>Mining
      lore:
      - <yellow><sender>, click here to redeem!
      slot: 19
      material: NETHERITE_PICKAXE
      amount: 1
      texture: ''
      glow: false
    acrobatics:
      name: <yellow>Acrobatics
      lore:
      - <yellow><sender>, click here to redeem!
      slot: 10
      material: NETHERITE_BOOTS
      amount: 1
      texture: ''
      glow: false
    woodcutting:
      name: <yellow>Woodcutting
      lore:
      - <yellow><sender>, click here to redeem!
      slot: 25
      material: OAK_LOG
      amount: 1
      texture: ''
      glow: false
    excavation:
      name: <yellow>Excavation
      lore:
      - <yellow><sender>, click here to redeem!
      slot: 14
      material: NETHERITE_SHOVEL
      amount: 1
      texture: ''
      glow: false
    unarmed:
      name: <yellow>Unarmed
      lore:
      - <yellow><sender>, click here to redeem!
      slot: 24
      material: CARROT_ON_A_STICK
      amount: 1
      texture: ''
      glow: false
    archery:
      name: <yellow>Archery
      lore:
      - <yellow><sender>, click here to redeem!
      slot: 12
      material: BOW
      amount: 1
      texture: ''
      glow: false
    taming:
      name: <yellow>Taming
      lore:
      - <yellow><sender>, click here to redeem!
      slot: 23
      material: LEAD
      amount: 1
      texture: ''
      glow: false
    navigation:
      name: <red>Previous Menu
      lore:
      - <gray>Left Click to go back!
      slot: 40
      material: COMPASS
      amount: 1
      texture: ''
      glow: false
      command: credits menu main
    fill:
      name: ''
      lore: []
      slot: 0
      material: BLACK_STAINED_GLASS_PANE
      amount: 1
      texture: ''
      glow: false
```