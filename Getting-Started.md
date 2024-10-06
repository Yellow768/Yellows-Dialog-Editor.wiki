## Home Page

When you first open the editor, you will be greeted with this screen

![Home Page](https://github.com/user-attachments/assets/0d27bce2-3ac0-4e75-8d3f-bb2fc53b1a05)



You will not have anything in the "Recently Opened Environments" section. That's okay. You need to go over to the left and click "Open Environment"

By default, you will be taken to your .minecraft/saves folder. To begin using the editor you need to choose a world for the editor to use as the environment. Select (but don't open) one of your world folders, and click "Select This Folder".

If this folder contains a customnpcs folder, the editor will continue with no issue. If it doesn't, you will receive a warning. You can still create dialog within this folder, but you will not have access to any quests/factions, and you will have to manually transfer the dialog files over to whichever world you want to use.

![Blank Editor](https://github.com/user-attachments/assets/d7902d3b-05ff-4b81-a4f3-a191c4545707)


Now, you will see this screen.


## Creating A New Category

On the left is all the existing dialog categories of this world. Any dialogs you have already created will be here.

To get started, click "Create New Category", and give it a name


## Adding Dialogs

The grey space will now be a black grid, and the top bar will have new buttons. Click "Add Dialog".

![New Dialog Node](https://github.com/user-attachments/assets/9708bdb9-df12-4ef1-9d57-a1426cbb5029)


A new [[Dialog Editor#Dialog Node|Dialog Node]] will appear. The top text field is the dialog's title, and the bottom text field is the actual text of the dialog. You can directly edit both from this screen, but in addition, clicking on the dialog node will reveal more options on the right in the [[Information Panel]], which can be revealed by clicking the center-right arrow button


![First Dialog Node](https://github.com/user-attachments/assets/22094216-a280-4a05-87e4-09a2e0bc6cde)


These are all the options that you can set in the in-game editor, such as faction point changes, starting quests, availability, and more. There is also a larger text field for the dialog's text.

## Adding Responses

Once you have written your dialog, you can click the large plus button on the node to add a [[Dialog Editor#Response Node|Player Response Option]]

![Response Node](https://github.com/user-attachments/assets/7e995ec2-e50e-4d2c-b147-dbadef32ad8d)


This is an option that the player can choose in response to the dialog. Response options are tethered to Dialog Nodes, you cannot have an isolated response node. 

If the response node is set to "Dialog", which it is by default, you can click the plus button to create and connect a new dialog node.


![Connected Dialog Node](https://github.com/user-attachments/assets/37342955-4ea8-4131-885a-c0b2bd746dc2)


You can also connect a response node by dragging the blue dot, and connecting it to a dialog node.

![Dragging Line](https://github.com/user-attachments/assets/84c0da4c-6ca6-41eb-8256-940a6dbd0ad6)



## Exporting The Dialog Tree

Once you have made a tree, there are two important buttons on the top menu. "Save" and "Export".


"Save" creates a .ydec (**Y**ellow's **D**ialog **E**ditor **C**ategory) file in category's folder in customnpcs/dialogs/ . This is just a simple text file that saves all nodes in the category, and their position. This file is **ONLY** for the editor, this is how the editor remembers the position of nodes and their connection. This does not make it show up in game.

"Export" creates all the necessary .json files that CustomNPCs uses for dialogs. This button **WILL** make your dialog appear in game. Select your version from the drop down menu, and click export.
As of writing, there have been no changes to the dialog format since 1.12.2. 1.12+ will work for all versions up to 1.20

In order for your changes to show up in game, you must run the command 

`/noppes dialog reload`


The mod keeps a cache of dialogs in memory, and does not directly read from the json files. You must run this command to update it's cache.

**IMPORTANT NOTICE**

Editing a dialog **in-game** overwrites it's JSON file. If you have exported your dialog, but forget to run the above command, and then edit the dialog inside the game, the mod will overwrite your new json file with old one. You will have to export it again in YDE.





### Editing Existing Dialogs

In the [[Categories|Category Panel]] on the left is all the current dialog categories in the world. If the editor does not have an associate .ydec file for that category, when you open it it will ask you to choose a starting dialog for the tree

![Choose A Starting Dialog](https://github.com/user-attachments/assets/de848a79-22c2-4c66-befd-84c0eb74a572)



This decides what is considered the root dialog for the rest of the tree. This will be the first and left-most dialog the editor creates. It will automatically create all the response options and other dialogs from here on out.

If it finds another dialog that has no connection to the root dialog, it will start a new tree and place it below the first one, and it will continue this process until every dialog is imported.

Unfortunately, the editor is limited in it's ability to organize the tree, and so you will likely have to spend some time rearranging your tree to be readable. Click [[Dialog Editor#Navigation Tools|here]] for some node movement tips.

![Imported Tree](https://github.com/user-attachments/assets/ed6908b9-e269-4604-af0f-d4ec6410c770)

This tree was automatically created by the editor



That is the end of the guide, and you should have enough now to get started with creating your dialog trees. You may browse the rest of the documentation to find more info on specific features of the editor.