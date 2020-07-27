There is no set way on how (or even if) you should use the values and data structures in this plugin, however, in all cases you *will* need to load the databases when the player loads the game, and you will need to have a basic of understanding how to get data from the databases. Unlike in the editor, the databases when they are loaded in-game are *not* dependent on the other databases, as they only contain ID references to other objects (rather than referencing specific instances). However, it goes without saying that if you have items that reference to perk IDs and you do not load the perk database, you will run into problems!

### Loading Databases
Each Scriptable Object in the plugin which forms a database inherits from the `JDatabase` type. However, they must be currently be cast as their respective types in order to function. i.e., the Item Database scriptable object must be of the type `ItemDatabase`, not `JDatabase`.

Loading the databases into your game is as simple as creating a static instance of the database when the game first loads, which the rest of your code can reference to. An example of this is shown below. In this example, I have two items in the item database: an Iron Helmet and a generic, unnamed item. A component on an empty game object named `LoadDatabases` has the databases loaded when it wakes up, then asks for an item count, which returns that there are two items in the databases (as expected):

![](https://i.imgur.com/csDfut5.png)

*As of 28 July 2020, a basic database loader can be added by clicking on `Create Loader` under `Window/Frontier Data Editors`.*

***

### Using Databases
Each database contains, generally, the same set of methods. The two most important methods you will use are the `.Contains(int id)` method, and the method which will return any database entry with the given ID. e.g., for the item database, you can find any item using `.Item(int id)`. Check the documentation for each data type for the correct syntax.

Following the example above, I iterate of the integers 1 to 5. If the item database contains an item with that ID, I have it print out the name of the item into the console:

![](https://i.imgur.com/KiLriBE.png)
