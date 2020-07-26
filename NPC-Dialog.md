### Properties
`string` **DialogName**

`int` **DialogID**

`string` **DialogText** - the text to be displayed when this dialog is triggered.

`Dictionary<int, string>` **DialogOptions** - used to set which dialog options this dialog option links to. For each KeyValuePair, `key` is the ID no. of the option to be linked to, and `value` is the text to be displayed as the option (i.e., what the player 'says' to the NPC).

`List<DialogTrigger>` **DialogTriggers** - defines what the dialog does when it is first displayed or when it closes.

`Dictionary<Tuple<int, int?>, int>` **RequiresSkills** - what level the player requires in various skills and skill specialisations in order for them to access this dialog. `key` is a tuple of SkillID and the SpecID (or 0 for no required Skill Specialisation). `value` is the required level.

`Dictionary<int, int>` **RequiresFactions** - what the player's standing must be with certain factions in order to access this dialog. `key` is the faction ID and `value` is the required points /reputation /standing.

`Dictionary<int, int>` **RequiresQuests** - what quests the player must be on and what stages they must be at in order for this dialog to be accessed. `key` is the Quest ID and `value` is the stage number

`Dictionary<int, int>` **RequiresItems** - what items must be in the player's inventory in order for this dialog to be accessed. `key` is the item ID and `value` is how many of those items are required.

### Dialog Triggers
`bool` **triggerOnStart** - does this event occur when the dialog is first reached, or afterwards?

`DialogTriggerType` **triggerType** - what type of trigger is this? This determines how the following values are assigned. See below.

`int` **triggerID**

`int` **triggerValue**

### (enum) DialogTriggerType
`public enum DialogTriggerType
{
    Quest_Reward,
    Quest_Objective,
    Set_Checkpoint,
    Item,
    Faction,
    Open_Vendor,
    Close_Dialog
}`

**Definitions**
* `Quest_Reward` - this dialog provides a quest reward. `triggerID` = quest ID, `triggerValue` = quest stage.
* `Quest_Objective` - this dialog completes the related objective of a quest stage. `triggerID` = quest ID, `triggerValue` = quest stage. If there are multiple objectives on this quest stage, you will have to ensure that this dialog only completes the objective which requires you to speak to this NPC.
* `Set_Checkpoint` - use this trigger type to set your NPC dialog to open at this stage if the player closes the dialog box. Useful for making NPCs not repeat themselves, or to change their greetings depending on the player's relation with them.
* `Item` and `Faction` - use this trigger type to add/subtract items from a player's inventory, or to add /subtract reputation.
* `Open_Vendor` - open a shop window to access the NPC's inventory.
* `Close_Dialog` - use this to close the dialog window instead of moving on to a new dialog option, i.e., to override all option links.

