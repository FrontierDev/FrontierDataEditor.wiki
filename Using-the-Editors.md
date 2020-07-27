There are countless ways you can make any type of game. The purpose of the Frontier RPG Editors is not to streamline you into making a game that looks, feels or plays in one particular way, but to give you the freedom to tailor your game's systems without concerning yourself about how you might easily build and interconnect the databases that form the foundation of it. This plugin provides no assets that change the appearance or functionality of your game and can be imported into any project for integration.

The purpose of this implementation guide is to explain my logic and reasoning behind that data structures in the plugin, which I first built in order to suit my own needs and then later refactored for the purpose of extensibility and general purpose usage. I will attempt to describe some of the ways that you can use the plugin's databases and editors to achieve some common features of (primarily) RPGs, as well as how they might be useful in other genres of games. I will do so in a chronological fashion.

### Contents
> * [Initialisation](https://github.com/FrontierDev/FrontierDataEditor/wiki/Getting-started)
> * [Slots and Stats](https://github.com/FrontierDev/FrontierDataEditor/wiki/Using-the-Editors/#behind-the-scenes-slots-and-stats)
> * [Skills](https://github.com/FrontierDev/FrontierDataEditor/wiki/Using-the-Editors/#implementing-skills)
> * [Spells](https://github.com/FrontierDev/FrontierDataEditor/wiki/Using-the-Editors/#adding-skills)

### Initialisation
See [Getting Started](https://github.com/FrontierDev/FrontierDataEditor/wiki/Getting-Started)

***

### Implementing Slots and Stats
[Item Slots](https://github.com/FrontierDev/FrontierDataEditor/wiki/Item-Slots) and [Stats](https://github.com/FrontierDev/FrontierDataEditor/wiki/Stats) are what they are. They are slots that items can be placed in and they are stats (*alt.* attributes, ability scores, etc.) that define a character's power, and which general increase as the game progresses. The first thing you will want to do is to set these up. As a general rule of thumb, it is always best to avoid taking things away after you have added them. 

In this example, I begin by creating six primary stats in the Stat Editor: constitution, dexterity, strength, intelligence, wisdom and charisma. I ensure that each stat can take a value from 0 to `int.MaxValue`. I then ascribe it two 'Flags': the `Item` flag will allow me to add this Stat to any item in the game (it will not show up as an option in the Item Editor if I do not add this flag). The second flag, `Primary`, will be used in the player's profile window later.

![](https://i.imgur.com/iGRxvxS.png)

Next, I head to the Item Slot Editor. Here, I create a total of 8 item slots to begin work on. 5 of them are given the category `Armour`, 2 of them are given the category `Weapon`, and 1 is given the category `Accessory`. These are the item slots that all players and NPCs in the game will have access to, and are now automatically included in all NPCs I make in the future.

![](https://i.imgur.com/Ig8XMJl.png)

***

### Implementing Skills
Now comes an important choice: how do I want skills to function in my game? In this plugin, each `Skill` has a list of `SkillSpecs` (short for 'Skill Specialisations'). Take the example of a skill that describes how well your character uses weapons, and let's call it 'Weapon Mastery'; it should be expected that the more the character uses, e.g., a mace, the better they become at using maces, but their proficiency with swords will be lesser. The Weapon Mastery skill, therefore, will have at least two specialisations: 'Swords' and 'Maces'.

![](https://i.imgur.com/CNihJ72.png)

Suppose, however, that you don't want to take this approach. What happens if I want to take a much more generalised approach, involving the idea of 'classes' in a D&D style? In this alternative, I can instead make a skill simply named 'Class', and then make specialisations based off of these more traditional RPG classes:

![](https://i.imgur.com/kcUPG5E.png)

In both cases, I will need to make Perks for each skill specialisation which define the rewards the player will receive for levelling up each specialisation. Since I do not have any spells to add (yet) I will be implementing some basic passive effects that can be unlocked, and this means I will need to create some auras to tell the game what bonuses to apply to the character. I begin by creating a simple aura that will increase the Strength stat that I created earlier by 5 points, and give it the `Invisible` flag so that the game will not display the aura's icon anywhere.

![](https://i.imgur.com/dQcaV5z.png)

Back in the Perks window, the new Aura that I have created now appeared. I add it to a new perk called 'Weapon Mastery I' and set it to be unlocked at Level 5. Back in the Skill window, I can now click open up any specialisation and find the perk Weapon Mastery I available, and I can now add it to any skill specialisation of my choosing. I go ahead an add it to the Mace specialisation and to the Fighter class, which will both unlock the permanent +5 Strength bonus at level 5.

![](https://i.imgur.com/eA4Bo3z.png)

![](https://i.imgur.com/KzYU98Q.png)

This process can be repeated for more auras, more perks, and spells as well. In this way, I can construct any skill system I want; for instance, I could have chosen some system between the two I have shown here. Suppose that I want a class system, but I want the specialisation system as well - for instance, what if I want to allow my player to be able to play as a wizard, and then specialisation into different schools of magic? In this scenario, I would set up the overarching `Skill` to be called 'Wizard', and then each `SkillSpec` to be the field of study that the wizard has specialised into:

![](https://i.imgur.com/sKQkpje.png)

What if you want your player to gain points in various stats each time they level up, though? It would be tedious and time-consuming to make potentially hundreds of perks, each with different unlock levels, only to add small numbers to various stats. In this scenario, I would make my own code to increase certain stats when the character levels up, rather than using perks (which you may still want to use to control the unlocking of spells and abilities).

### Adding Spells
Now that some skills have been set up, it's time to add a few spells. For the sake of this part of the guide, I will be adding spells to the DND-type skill system from the previous section. First, I make an Aura that increases the character's Intelligence by +1 and add it to a Perk entitled 'Wizard I', which will contain the first spell unlocks for the Wizard class I made earlier. This perk will also contain a basic spell, Magic Missile, which I construct in the editor by giving it two effects:

![](https://i.imgur.com/0YzOsIv.png) 

The first effect has the `Dice` flag, which my damage-calculating code will use to get the values of `effectValue` and `effectMiscA` for this effect. `effectValue` will give me the number of sides on the dice to be rolled (i.e., the range of integers to select from at random) and `effectMiscA` will tell me how many times to roll the dice. The second effect has the `Damage` flag, which my implementation will use to get the `effectValue` property and add it to the outcome. Alternatively, however, I could include the base damage of the spell into the first effect using `effectMiscB`:

![](https://i.imgur.com/7pQkc3R.png)

in which case, my damage-calculating code in-game would look something like `((int)effectMiscA * Random.Range(effectValue) + (int)effectMiscB)`, remembering to down-cast the `effectMiscA` and `effectMiscB` values.

I switch to the 'Costs' tab and choose what the spell will cost. For this purpose, I went back to the Stat editor and added a new stat called 'Mana', which will represent the player's capacity for casting spells. I decided Magic Missile will cost 50 points of Mana to cast, and for good measure I also made it cost 1x Iron Helmet (for 'reasons').

![](https://i.imgur.com/A1QxKiK.png)

Finally, I add the spell to the Wizard I perk, and add the Wizard I perk to the Wizard Specialisation I made earlier. Now my player's will gain +1 Intelligence and unlock Magic Missile at level 2!

![](https://i.imgur.com/bX4JfDw.png)