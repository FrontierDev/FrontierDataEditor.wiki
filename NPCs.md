Most RPGs contain a large number of **Non-Player Characters** (NPCs), each with their own attributes, inventories and dialog options. The NPC database allows these properties of an NPC to be set. Information on an NPC added to the NPC database can be obtained at runtime using the `public NPC NPC(int npcID)` method in `NPCDatabase`.

### Properties
`string` **NpcName**

`int` **NpcID**

`string` **NpcTitle** - a title to be displayed along with the NPC's name, or just a descriptor if you don't want to display one.

`string` **NpcCategory** - a custom category for making searching /sorting easier.

`Dictionary<int, float>` **NpcStats** - a list of stats that the NPC has. It will automatically contain any stat that isn't flagged as `PC_Only`. `key` 
is the stat ID and `value` is the value of the stat.

`Dictionary<int, int>` **NpcEquipment** - what the NPC has equipped. `key` is the ID number of the slot that `value` is in.

`Dictionary<int, int>` **NpcInventory** - what is in the NPC's inventory. `key` is the ID of the item and `value` is how many of that item the NPC has.

`Dictionary<int, int>` **NpcFactions** - the NPC's standing /reputation with various factions. `key` is the faction ID and `value` is the number of points /standing /reputation the NPC has.

`List<int>` **NpcSpells** - a list of spells that the NPC has, referenced by their ID number.

`List<NPCDialog>` **NpcDialog** - contains all dialog options for the NPC.

### NPC Dialog
See [NPC Dialog](https://github.com/FrontierDev/FrontierDataEditor/wiki/NPC-Dialog).