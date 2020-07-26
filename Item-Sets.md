In many RPGs, the player receives bonuses for equipping a **set** of items, encouraging the collection of related items. For each additional piece of the set the player has equipped, a new bonus is added.

### Properties
`string` **SetName**

`int` **SetID**

`string` **SetCategory** - a custom category for easy referencing/searching.

`Dictionary<int, int>` **SetBonuses** - the auras that are applied when parts of this item set are equipped. `key` = how many pieces must be applied for the value to be applied; `value` = the ID no. of the aura to apply.

`List<int>` **SetItems** - which items belong to this set.