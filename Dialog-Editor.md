
The Dialog Editor is where all dialogs and responses are created, through the use of nodes.

It displays the dialog tree for the currently selected [[category|Categories]]

![Dialog Editor](https://github.com/user-attachments/assets/928f2806-21fa-4db4-9493-f7c37fa14a88)

## Dialog Node

![Dialog Node](https://github.com/user-attachments/assets/c264a219-cb2f-4565-9729-3066d7f4adda)


Dialog Nodes represent a dialog in the category. In the mod, a dialog is a .json file with a numerical id (e.g 123.json). They are the individual building blocks of a dialog tree. 

Dialog Nodes are created by clicking "Add Dialog" in the top panel, or using the shortcut Control + Space, or by using the shortcut Control + R while selecting a Response Node

Dialog Nodes contain all the configuration options that dialogs have, and have two textboxes for editing the dialog and title.

Selecting a dialog will display its settings in the [[Information Panel]].

The plus button adds a [[#Response Node]] to the editor, connected to the dialog.


## Response Node

![Response Option Node](https://github.com/user-attachments/assets/6b4faec1-7be2-4425-b571-2d957df6bf42)

Response Options are the choices the player has on a dialog

Response Nodes are created by clicking the plus button on a [[#Dialog Node]], or with the shortcut Control + R while selecting a dialog node.

Response Nodes are tethered to their parent dialog, and can only be tethered to one parent dialog.

If a response node is disconnected from it's parent, it becomes an **Orphaned Response Node**, and as it has no parent dialog, will not be exported to the game.

These nodes represent the Response Options players can choose in a dialog.

The Colored Square defines what color the response option will appear as in game.

You may change what the Response Option does


| Option          | Description                                                   |
| --------------- | ------------------------------------------------------------- |
| Dialog          | Opens the connected dialog                                    |
| Role            | Opens the NPC's role screen (i.e traders)                     |
| Execute Command | Executes a command. A new textbox is revealed for the command |
| Close           | Closes the dialog                                             |
| Disabled        | Option does not appear                                        |

If the Response Option Node is set to Dialog, you can create and connect a new Dialog Node by clicking the plus button, or by using the shortcut Control + R

You can also drag the blue dot to connect the line to another dialog.

![Dragging Connection](https://github.com/user-attachments/assets/78638f5d-40f1-4c7c-b675-e981b51a2e29)


The ID spin value is the ID of the dialog it's connected to. Changing this value will also change what dialog the response is connected to. This can be used to connect to dialogs that are outside of the current category.


Multiple responses can connect to 1 dialog node, but a response node cannot connect to multiple dialogs.

**A response node can have exactly 1 parent, and exactly 1 connected dialog**

![Multiple Nodes to One Dialog](https://github.com/user-attachments/assets/1bb47298-699e-4014-8df2-fab51c9a52be)


To switch the order of response options on a dialog node, hold Alt while dragging the response node over another to swap them.

This also works with *other* dialog nodes, if you need to switch responses to a different dialog.

![switching_responses](https://github.com/user-attachments/assets/8ad8010e-169a-490d-9db3-336c3a6f454a)

You can also orphan the response node by disconnecting it from it's parent, and connecting it to a new dialog.


## Color Organizer

The color organizer is an editor only node that helps with organization. It has no effect on the dialog in game.

The color organizer can be set to any color, given any name, and scaled to any size. Clicking the lock icon will prevent deletion, and the color, name, or size from being changed.

![Color Organizer](https://github.com/user-attachments/assets/688c573d-52e0-4d17-bad5-22f845b042b2)


The Color Organizer renders behind all other nodes.

The Node is intended to group nodes together, so that you may keep track of how your tree flows.

![Color Organizer In Use](https://github.com/user-attachments/assets/136eb69d-726e-4c98-946d-d4dc31beb6a8)



## Navigation Tools


There are number of short cuts and features of the editor to help with navigation.

#### Selecting Multiple Nodes

You may drag select any number of nodes you wish and move them at once.

You can also hold Control while clicking nodes to select multiple.

Double Clicking a node will attempt to select all nodes further in the tree from that point.

#### Moving With The Keyboard

Using Control and the arrow keys will allow you to move the camera around the editor

With a node selected, holding Alt, and using the arrow keys will select the next node in the tree, in that direction, and move the camera to center it.

Holding Alt + Shift and using the arrow keys, will switch between all responses that are connected to this dialog node (not child response nodes, responses that lead to this node)

![alt_moving 1](https://github.com/user-attachments/assets/f0b3a41c-edbc-48a3-bce1-f477522b266e)



## Exporting


In the Top Panel menu, there are two buttons. Save and Export

**Save** creates a .ydec file in the category's folder. This is only to save the position of nodes for the editor.

**Export** creates all the necessary .json files for the dialog to show up in game. After exporting, you must run the command 

/noppes dialog reload