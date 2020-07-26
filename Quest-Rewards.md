Upon completing a [Quest Stage](https://github.com/FrontierDev/FrontierDataEditor/wiki/Quest-Stages), the player can receive a **reward**. This might come in the form of item(s), experience points or faction points.

### Properties
`StageRewardType` **rewardType** - what type of reward this is; see below.

`int` **rewardID** - the ID no. of the Item, Skill, Perk, Aura or Faction that is applied.

`int` **rewardAmount** - the quantity of items, the amount of experience to obtain in a skill, or the amount of points to obtain with a faction.

### (enum) Stage Reward Types
`public enum StageRewardType {
    Item,
    Skill,
    Perk,
    Aura,
    Faction,
    Other
}`