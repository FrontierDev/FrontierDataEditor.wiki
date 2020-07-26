## Creating the Databases
All editor windows are found under **Window/Frontier Data Editors**. Upon first loading a project, only the *Initialise* button should be available. *Window/Frontier Data Editors/Initialise* will create three folders in your Assets directory: "Databases", "StreamingAssets" and "StreamingAssets/Databases". In addition, it will grant access to the Manager, found under *Window/Frontier Data Editors/Manager*.

> The purpose of these folders is as follows. The Frontier RPG Editors operate by creating a scriptable object in your Assets/Databases folder, then editing that scriptable object. Any changes made are then stored in Assets/StreamingAssets/Databases as .json files. 

Now open the manage from *Window/Frontier Data Editors/Manager*. Here you will find an exhaustive list of data paths for both scriptable objects and .json files. I don't personally recommend changing the paths, but how you structure your assets folder is your choice and not mine. If you do, there are two important things to note:

1. The editor loads scriptable objects using `AssetDatabase.LoadAssetAtPath<T>(string assetPath)`, and therefore any change made to the Database path in the manager should be relative to the project folder.
2. The scriptable objects (both in-game and when being initialised in the editor) deserialise .json files using `        File.CreateText(Application.dataPath + PlayerPrefs.GetString(...));` (et cetera). Therefore, any changes made to the JSON path in the manager should be relative to the *assets* folder, and must included a forward slash '/'.

When you first open the Manager, click 'Create' next to each line. This will populate the folders made during initialisation with the required databases and .json files. **You must create and initialise all databases for this plugin to work, as all but three of them interconnect with each other**. I do not intend to change this in the future. Below is image showing databases (y-axis) vs. their dependencies (x-axis):

![](https://i.imgur.com/h6FPhZq.png)

Lastly, you should find that all of the previously-locked selections under Window/Frontier Data Editors are now available. Click each one in turn to initialise the corresponding database. Some of the database windows will not stay open until their dependencies have also been initialised - this is intended. You can track which databases have been initialised in the manager. When all databases have been initialised, the plugin is ready to be used.

## General Use
Save often. In most cases the databases will autosave when changes have been made, but there is no harm in pressing the 'Save to JSON' button at the top of each window.

Unexpected behaviour can usually be fixed by turning it on and off again (closing and re-opening the window), but your databases and .json files will typically be safe. That being said, there should be very few (if any) errors. If there are, please submit an Issue describing the steps you took.

If an error is thrown, it is probably because you have edited a database which another depends on - e.g., you have assigned an item to an npc, but then deleted that item, and now the editor is trying to display an item that doesn't exist (for the record, as of writing this, this particular example does not occur...). If reloading the database does not fix it, you may have to open up the .json file (not the scriptable object!) and remove the offending ID number from the affected object(s).