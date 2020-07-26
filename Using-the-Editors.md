There are countless ways you can make any type of game. The purpose of the Frontier RPG Editors is not to streamline you into making a game that looks, feels or plays in one particular way, but to give you the freedom to tailor your game's systems without concerning yourself about how you might easily build and interconnect the databases that form the foundation of it. This plugin provides no assets that change the appearance or functionality of your game and can be imported into any project for integration.

The purpose of this implementation guide is to explain my logic and reasoning behind that data structures in the plugin, which I first built in order to suit my own needs and then later refactored for the purpose of extensibility and general purpose usage. I will attempt to describe some of the ways that you can use the plugin's databases and editors to achieve some common features of (primarily) RPGs, as well as how they might be useful in other genres of games. I will do so in a chronological fashion.

### Initialisation
See [Getting Started](https://github.com/FrontierDev/FrontierDataEditor/wiki/Getting-Started)

### Behind the Scenes: Slots and Stats
[Item Slots](https://github.com/FrontierDev/FrontierDataEditor/wiki/Item-Slots) and [Stats](https://github.com/FrontierDev/FrontierDataEditor/wiki/Stats) are what they are. They are slots that items can be placed in and they are stats (*alt.* attributes, ability scores, etc.) that define a character's power, and which general increase as the game progresses. The first thing you will want to do is to set these up. As a general rule of thumb, it is always best to avoid taking things away after you have added them. 

In this example, I begin by creating six primary stats in the Stat Editor: constitution, dexterity, strength, intelligence, wisdom and charisma. I ensure that each stat can take a value from 0 to `int.MaxValue`. I then ascribe it two 'Flags': the `Item` flag will allow me to add this Stat to any item in the game (it will not show up as an option in the Item Editor if I do not add this flag). The second flag, `Primary`, will be used in the player's profile window later.

![](https://i.imgur.com/iGRxvxS.png)

Next, I head to the Item Slot Editor. Here, I create a total of 8 item slots to begin work on. 5 of them are given the category 'Armour', 2 of them are given the category 'Weapon', and 1 is given the category 'Accessory'.

![](https://i.imgur.com/Ig8XMJl.png)