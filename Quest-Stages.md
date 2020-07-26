A **quest stage** can consist of one or many objectives that must be completed in order to advance. The completion of a quest stage might yield a reward in itself. A [Quest](https://github.com/FrontierDev/FrontierDataEditor/wiki/Quests) may contain one or multiple stages.

### Properties
`string` **stageName**

`int` **stageID**

`string` **stageDescription** - text to summarise the stage of the quest that the player is on.

`List<QuestReward>` **stageRewards** - a list of rewards that the completion of this stage gives. Might not necessarily be a reward, but can also be something that an NPC gives to the player to continue the quest with.

`List<QuestObjective>` **stageObjectives** - a list of objectives that the player must complete in order to advance on to the subsequent stage of the quest.

### Quest Rewards
See [Quest Rewards](https://github.com/FrontierDev/FrontierDataEditor/wiki/Quest%20Rewards).

### Quest Objectives
See [Quest Objectives](https://github.com/FrontierDev/FrontierDataEditor/wiki/Quest%20Objectives).

