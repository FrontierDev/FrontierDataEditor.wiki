The **Frontier RPG Editors** are a series of Unity Editor windows designed to make the process of creating complex game data structures much more user-friendly. The editors interact with JDatabases, which derive from Unity's Scriptable Object class, and serialise the data in .json files. At runtime, these JDatabases can be create and the .json files deserialised to populate them. 

The editors, as the name suggests, are designed with RPGs in mind, but in reality they can be extended to almost any type of game with the correct implementation on your behalf. The editors offer a complete customisation over the most common elements of any RPG: skills, spells, items, quests, factions and NPCs, among other behind-the-scenes things such as spell effects, attributes and item slots. With just a few clicks of a button, you can skip out on the tedium of setting up your own databases and get straight into the implementation.

![](https://i.imgur.com/bQe7XAE.png)

The editors are all build using the Unity GUI, using default textures - no additional clutter required. Although they have been built for a personal project, they have been designed with the knowledge that *not all games are the same*. Many of the fields and properties editable in these editors can be utilised no matter the implementation, and this documentation highlights some of the ways that you might want to use these editors for your purpose. Unlike some RPG editors, **this plugin does not dictate what your game looks like**; it is a basis for you to work your own code off of, rather than providing an all-in-one solution!

If you find any issues or errors while using this plugin, please submit an Issue here on github and I will commit my attention to fixing it ASAP!

