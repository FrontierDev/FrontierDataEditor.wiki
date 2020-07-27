An **Aura** is an effect that can be applied to player and non-player characters, falling into two categories: 'buffs' (beneficial auras) and 'debuffs' (harmful auras). Information on an aura added to the aura database can be obtained at runtime using the `public Aura Aura(int auraID)` method in `AuraDatabase`.

### Properties
`string` **AuraName**

`int` **AuraID**

`string` **AuraDesc** - a short description of the effect this aura has

`AuraEffectType` **AuraEffectType** - *options*: None, Skill, Stat - whether the aura affects a skill, stat or neither

`int` **AuraValue** - how much a skill or stat is modified by, or used to indicate how much damage the aura should do.

`float` **AuraDuration** - only usable with the 'Has_Duration' flag.

`float **AuraInterval** - only usable with the 'Has_Interval' flag.

`float` **AuraChance** - value from 0 to 1 inclusive. Only usable with the 'Has_Chance' flag.

`string` **AuraEffectName** - if AuraEffectType is equal to .Skill or .Stat, this property defines the name of the skill to be affected. Case Sensitive.

`Texture2D` **AuraIcon** - must be from a `.png` file. Use `.GetIcon();` to get this icon.

`List<AuraFlag>` **AuraFlags** - a list of Aura Flags that have been added to this aura, which you can use to control how they are used.

### Aura Flags
`public enum AuraFlag {
    Harmful,
    Invisible,
    Has_Duration,
    Has_Interval,
    Has_Chance,
    Active_OnEquip,
    Active_OnUse,
    LENGTH  //DO NOT REMOVE!
}`