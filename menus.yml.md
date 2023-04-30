**menus.yml** is responsible for all menu configuration. 
* Config sections are broken down by menu type (config, main, redeem).
* All options can be reloaded via /credits reload.
* All name and lore options are parsed the same as plugin messages.

#### Config Menu 
```yml
# Menu type
config:
  #Inventory title of the menu. Does not update.
  title: <dark_gray>Edit Your Configuration...
  # Menu size
  slots: 54
  # If the menu has a filler/border item. Configured using "items.fill".
  fill: false
  # If the menu has a navigation item. Configured using "items.navigation".
  navigation: false
  # All menu items
  items:
    # Item shown for each setting that can be changed via menu.
    settings:
      # Name of the item. Not used in this case.
      name: ''
      # Lore of the item. Supports multiple lines.
      lore:
      - <gray>Click here to edit this config option!
      # Slot of the item. Not used in this case.
      slot: -1
      # Material type of the item.
      material: REDSTONE
      # Amount of the item stack.
      amount: 1
      # Base64 texture string of the item. If this is used, a skull will attempt to be parsed regardless of material option.
      texture: ''
      # if the item should glow via hidden enchantment.
      glow: false
    navigation:
      name: <red>Previous Menu
      lore:
      - <gray>Left Click to go back!
      slot: 49
      material: COMPASS
      amount: 1
      texture: ''
      glow: false
      command: credits menu main
    messages:
      name: ''
      lore:
      - <gray>Click here to edit this config option!
      slot: -1
      material: WRITABLE_BOOK
      amount: 1
      texture: ''
      glow: false
    fill:
      name: ''
      lore: []
      slot: 0
      material: BLACK_STAINED_GLASS_PANE
      amount: 1
      texture: ''
      glow: false
```


```yml

main:
  title: <#ff253c><bold>MCMMO Credits
  slots: 54
  fill: false
  navigation: false
  items:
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
    redeem:
      name: <green>Redeem MCMMO Credits!
      lore:
      - <gray>Left Click to redeem Credits!
      slot: 15
      material: EMERALD
      amount: 1
      texture: ''
      glow: false
      command: credits menu redeem
    fill:
      name: ''
      lore: []
      slot: 0
      material: BLACK_STAINED_GLASS_PANE
      amount: 1
      texture: ''
      glow: false
    config:
      name: <#FF253C>Edit Config
      lore:
      - <gray>Left Click to edit config!
      slot: 11
      material: DIAMOND
      amount: 1
      texture: ''
      glow: false
      command: credits menu config
redeem:
  title: <dark_gray>Redeem Your Credits...
  slots: 45
  fill: false
  navigation: false
  items:
    repair:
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
    fill:
      name: ''
      lore: []
      slot: 0
      material: BLACK_STAINED_GLASS_PANE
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
```