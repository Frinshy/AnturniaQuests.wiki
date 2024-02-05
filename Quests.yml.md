### Description:
```yml
[the internal id of the quest]:
  friendlyName: [String; the  name shown in menus and messages]
  description: [String; the describtion of the quest]
  category: [String; the category you want this quest to be put in]
  oneTime: [Boolean; whether the quest should be completed several times or just ones]
  requirements:
    [String; Minecraft item name]: [Integer; amount]
  rewards:
    items:
      - material: [String; Minecraft item name]
        amount: [Integer; amount of the item]
    commands:
      - name: [String; name of the command, displayed in the quest inventory]
        command: [String; the command you want to execute, %player% as a placeholder for the player completing the quest]
    money: [Double; the amount of money you want to give the player]
```


### Example:
```yml
combat1:
  friendlyName: Zombie Slayer
  description: The zombie apocalypse is upon us! Eliminate 20 zombies and collect
    their rotten flesh.
  category: combat
  oneTime: false
  requirements:
    ROTTEN_FLESH: 20
  rewards:
    items:
      - material: IRON_SWORD
        amount: 1
      - material: GOLDEN_APPLE
        amount: 2
    commands:
      - name: "1x Diamond Sword"
        command: "/give %player% diamond_sword"
    money: 2
```