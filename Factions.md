A **faction** is a group of NPCs that behave in a set way towards the player character and towards other NPCs. Factions can range between anything from large kingdoms and coalitions down to small groups, or be as generic enough to cover hostile wildlife.

### Properties
`string` **FactionName**

`int` **FactionID**

`string` **FactionShortDesc** - a short description of the faction, e.g., who it's leader is, or what the faction does.

`string` **FactionCategory**

`int` **FactionMaxStanding** - use this to set a limit on how many points (reputation, standing, favour etc.) you players and NPCs to have with this faction.

`Texture2D` **FactionIcon** - must be a .png file.

`string` **FactionDescPath** - the path of a text file containing a longer, more verbose description of the faction and it's background.

`List<FactionFlag>` **FactionFlags** - a list of Faction Flags that have been added to this faction, which you can use to control how they are used.

### Methods
Use .GetIcon() to get the faction icon in your own code.

### Faction Flags
`public enum FactionFlag {
    Invisible,
    NPC_Only,
    LENGTH //DO NOT REMOVE!
}`