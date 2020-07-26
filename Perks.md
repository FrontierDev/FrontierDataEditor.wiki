A **perk** can be thought of as a collection of passive effects (auras) and usable spells that the player can unlock when they reach a certain level in a skill. Perks work in conjunction with skills, and more specifically with skill specialisations, each of which contains a list of perks.


### Properties
`string` **PerkName**

`int` **PerkID**

`string` **PerkDesc** - a short description of the perk

`Texture2D` **PerkIcon**

`int` **PerkUnlockLevel** - the level at which this perk is unlocked.

`List<int>` **PerkAuras** - a list of auras that this perk applies when the player obtains it, e.g., a passive bonus to a stat /attribute.

`List<int>` **PerkSpells** - a list of spells that this perk teaches or allows to be taught when the player has obtained it.

### Methods
Use .GetIcon() to get the aura icon in your own code.