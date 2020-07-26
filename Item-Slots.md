Define where items can be equipped by players and NPCs.

### Properties
`string` **SlotName**

`int` **SlotID**

`SlotType` **SlotCategory**

`Texture2D` **SlotIcon** - must be a `.png` file. Obtain using `.GetIcon();`.

### (enum) Slot Type
`public enum SlotType {
    None,
    Weapon,
    Armour,
    Accessory,
    Other
}`