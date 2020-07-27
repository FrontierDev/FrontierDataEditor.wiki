Many types of **items** exist in RPGs, often with complex behaviour and many attributes that define them. This enables those attributes and behaviours to be easily modified and referenced in your implementation, including a complete list of requirements that the player needs in order to be able to equip and use them. Information on an item added to the item database can be obtained at runtime using the `public Item Item(int itemID)` method in `ItemDatabase`.

### Properties
`string` **ItemName**

`int` **ItemID**

`string` **ItemShortDesc** - a short description of the item.

`string` **ItemLongDesc** - a longer description of the item, if necessary. 

`string` **ItemCategory** - a custom category that this item belongs to.

`float` **ItemWeight** - the weight of this item, nominally in kg.

`float` **ItemValue** - the base value of this item (no units). Not available when the `No_Trade` flag is selected.

`int` **ItemQuality** - the integer quality of this item. How you interpret these values is up to you.

`int` **ItemMaxStack** - how many of these items can be stacked together in the inventory (optional). Requires the `Stackable` flag.

`Texture2D` **ItemIcon** - must be a `.png` file. Obtain using `.GetIcon();`.

`List<ItemFlag>` **ItemFlags** - a list of flags assigned to the item to control it's behaviour in your code.

`List<int>` **ItemPerks** - a list of perks required by the player in order for this item to be used.

`List<int>` **ItemAuras** - a list of auras that this item applies to the player when it is used or equipped.

`List<int>` **ItemSlots** - a list of slots that this item can be equipped in. e.g., a helmet will only have 1 slot, whereas you may want a ring to be equipped in one of 2 slots (left hand vs. right hand)

`Dictionary<int, float>` **ItemStats** - a list of stats that this item modifies when it is equipped. `key` = (int) ID no. of the stat to be modified, `value` = (float) amount to modify the stat by.

### (enum) Item Flags
`public enum ItemFlag {
    Equipment,
    Stackable,
    Consumable,
    No_Trade,
    Has_Expiration,
    LENGTH
}`

**Definitions**
* `Equipment` - a very important flag. If you want this item to be equipped by NPCs, then you **must** give this item the Equipment flag.
* `Stackable` - allows the item to be stacked according to the `ItemMaxStack` value.
* `Consumable` - for things like food, potions and water.
* `No_Trade` - this item cannot be traded, and therefore has no value.
* `No_Destroy` - this item cannot be destroyed.
* `Has_Expiration` - for items that expire.
* `LENGTH` - must always be at the end of the Item Flags enum.