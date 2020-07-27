**Spells** should need no introduction. Here, you can define the effects, cast times, costs and various other properties of a spell available to both players and NPCs. Information on an spell added to the spell database can be obtained at runtime using the `public Spell Spell(int spellID)` method in `SpellDatabase`.

### Properties
`string` **SpellName**

`int` **SpellID**

`string` **SpellDesc** - a short, textual description of the spell.

`float` **SpellCooldown** - used to define the delay between the end of the cast time and the start of the next cast of this spell.

`float` **SpellCastTime** - used to define how long it takes this spell to complete.

`Texture2D` **SpellIcon** - must be a `.png` file. Obtain using `.GetIcon();`

`List<SpellEffect>` **SpellEffects** - a list of Spell Effects; see below.

`List<SpellReagent>` **SpellReagents** - a list of Spell Reagents; see below.

`List<SpellFlag>` **SpellFlags** - a list of flags assigned to this spell.

### Spell Effects
A spell may contain multiple spell effects. For instance, a fireball spell that sets the enemy on fire may have two effects: the first deals immediate damage, whilst the second applies an aura to deal damage over time.

`string` **effectName**

`SpellEffectType` **effectType**

`float` **effectDuration** - how long the effect lasts for, if any.

`int` **effectValue** - use this field for entering ID numbers, e.g., an item ID if you want the spell to create an item, or an aura ID if you want the spell to apply an aura. Then use the miscellaneous values for values such as quantities. e.g., if I want the spell to give the player five items with ID no. 32, I would set `effectValue` to 32 and `effectMiscA` to 5.

`float` **effectMiscA** - note that both MiscA and MiscB are floats, so you might have to down-cast in your implementation.

`float` **effectMiscB** 

`string` **effectMiscString** - in case you need to pass a string (e.g., a message?), or for anything not covered by ID numbers (e.g., schools of damage).

### Spell Reagents
Spells may require certain items to cast.

`int` **itemID**

`int` **itemQuantity**

### (enum) Spell Effect Types
`public enum SpellEffectType {
	Default,
	Apply_Aura,
	Cancel_Aura,
	Damage
}`

### (enum) Spell Flags
`public enum SpellFlag {
	Invisible,
	No_Castbar,
	Deals_Damage,
	LENGTH //DO NOT REMOVE!
}`