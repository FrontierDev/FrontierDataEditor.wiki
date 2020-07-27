Define where items can be equipped by players and NPCs. Information on an item slot added to the slots database can be obtained at runtime using the `public ItemSlot Slot(int slotID)` method in `ItemSlotDatabase`.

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