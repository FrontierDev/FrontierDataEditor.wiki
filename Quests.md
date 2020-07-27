**Quests** are completed by adventuring players for (sometimes) lucrative rewards. In some games, they consist of just one stage and one objective, whilst in others they may be much longer, with branching objectives and sub-stories to complete. This editor gives the option of both. Information on an quest added to the quest database can be obtained at runtime using the `public Quest Quest(int questID)` method in `QuestDatabase`.

### Properties
`string` **QuestName**

`int` **QuestID**

`string` **QuestShortDesc** - a short description or summary of the quest.

`string` **QuestLongDesc** - a longer description of the quest, e.g., for providing context to the player.

`string` **QuestCategory** - a custom category for easier referencing /searching

`int` **QuestCooldown** - how often a quest can be repeated. Only useful with the `Repeatable` quest flag.

`List<QuestStage>` **QuestStages** - the stages of the quest.

`List<QuestFlag>` **QuestFlags** - primarily used to control how a quest is handled by the GUI (optional)

`Dictionary<Tuple<int, int?>, int>` **RequiresSkills** - the skills and specialisations required for this quest, and the associated level in that specialisation /skill. `key` is a tuple of SkillID and the SpecID (or 0 for no required Skill Specialisation). `value` is the required level.

`Dictionary<int, int>` **RequiresFactions** - defines how many points (reputation, standing, etc.) the player needs with the given faction. `key` is the faction ID, `value` is the required standing.

`Dictionary<int, int>` **RequiresQuests** - defines what quests the player must have completed to the required stage. `key` is the Quest ID, `value` is the stage number.

### Quest Stages
See [Quest Stages](https://github.com/FrontierDev/FrontierDataEditor/wiki/Quest%20Stages).

### (enum) Quest Flags
`public enum QuestFlag 
{ 
    Generic,
    Main,
    Repeatable,
    Other,
    LENGTH //DO NOT REMOVE!
}`

**Definitions**
* `Generic` - for any kind of quest. This is the default.
* `Main` - for a quest you might want to flag as being important to the main story of your game.
* `Repeatable` - for quests that the player can complete more than once.
* `LENGTH` - must always be at the end of the enum.