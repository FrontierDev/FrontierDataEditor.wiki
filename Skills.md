**Skills** contain a list of Specialisations (or 'sub-skills'), which themselves have a list of perks. Skills can be implemented in various ways, from the player having only one skill (their RPG class) to having multiple skills (their trade skills /professions). Information on an skill added to the skill database can be obtained at runtime using the `public Skill Skill(int skillID)` method in `SkillDatabase`.

### Properties
`string` **SkillName**

`int` **SkillID**

`string` **SkillShortDesc** - A short description of the skill (optional).

`string` **SkillLongDesc** - A longer description of the skill (optional).

`Texture2D` **SkillIcon** - obtained from .GetIcon();

`List<SkillSpec>` **Specialisations** - The list of specialisations in the skill.


### SkillSpec Properties
`string` **specName **

`int` **specID**

`string` **specDescription** - A short description of the skill specialisation (optional).

`List<int>` **specPerks** - A list of perks that the skill specialisation grants access to.

`Texture2D` **specIcon** - get this with .GetIcon();