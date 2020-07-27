Sometimes called attributes, a **stat** is a value that is modified in-game. It can range from anything from maximum health to attack speed to how quickly the player's energy regenerates. They are applied to both PCs and NPCs. Information on an stat added to the stat database can be obtained at runtime using the `public Stat Stat(int statID)` method in `StatDatabase`.

### Properties
`string` **StatName **

`int` **StatID**

`float` **StatMinValue** - zero by default, but you might want this to be different.

`float` **StatMaxValue** - 100 by default.

`Texture2D` **StatIcon** - must be a `.png` file. Obtain using `.GetIcon();`

`List<StatFlag>` **StatFlags** - a list of flags assigned to the stat.

### (enum) Stat Flags
`public enum StatFlag {
    NPC_Only,
    PC_Only,
    Invisible,
    Primary,
    Item,
    LENGTH  //DO NOT REMOVE!
}`

**Definitions**
* `NPC_Only` and `PC_Only` flags will make these stats only accessible to NPCs and players, respectively.
* Use the `Invisible` flag if you want to hide the stat from the GUI (e.g., from the character's profile window).
* `Primary`, `Secondary` and `Tertiary` are optional flags which help with grouping stats on the GUI. e.g., you can separate them into these categories to prioritise showing some stats before others.
* `Item` is a very important flag. **Any stat that you want to appear on an item must have this flag.**