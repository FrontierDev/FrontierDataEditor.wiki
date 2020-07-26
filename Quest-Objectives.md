A [Quest Stage](https://github.com/FrontierDev/FrontierDataEditor/wiki/Quest-Stages) can have multiple objectives. Each objective corresponds to the collection of an item or the arrival at a certain location.

### Properties
`int` **objectiveID**

`string` **objectiveDesc**

`List<StageObjectiveFlag>` **objectiveFlags**

`float[]` **values** - an array of values. **IMPORTANT** The editor changes specific elements of this array according to the objective flag (see below). **In addition, the length of this array is ALWAYS 4**.

### (enum) Stage Objective Flags
`public enum StageObjectiveFlag {
    Location,
    Item,
    Other
}`

**Definitions**
`Location` - uses 4 elements of the `values` array, in order: location X coordinate, location Y coordinate, location Z coordinate, proximity. The last value ('proximity') defines how close the player can get to the coordinate in order for the objective to be met.

`Item` - uses 2 elements of the `values` array, in order: item ID, item quantity. You may need to downcast these values.

`Other` - use this if you want a quest objective not defined by the editor, but one that can be set with just 4 float values nonetheless.