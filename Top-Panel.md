
The top panel contains various functions for the current [[dialog category|Categories]], and the editor.

![Top Panel](https://github.com/user-attachments/assets/4b9c7ac2-6dbf-4a7f-ab3f-d320768df149)


| Button              | Description                                                        |
| ------------------- | ------------------------------------------------------------------ |
| Add Dialog          | Adds a new dialog node                                             |
| Add Color Organizer | Adds a new color organizer                                         |
| Save                | Saves the category's .ydec file                                    |
| Export              | Exports the category into the properly formatted dialog json files |
| Version             | Changes which version the editor exports to.                       |
| Category Options    | Displays drop down menu for various category functions             |
| Editor Settings     | Opens the Editor Settings                                          |
| Return To Home      | Returns to Home Page                                               |

#### Saving and Exporting

**Saving** saves the category's .ydec file (Yellows Dialog Editor Category).
This file is only used by the editor. It is a simple text file that saves the position and settings of all the nodes in the dialog tree. This **DOES NOT** make the dialog appear in game

**Export** creates the .json files for CustomNPCs from the dialog nodes. This **DOES** make it appear in game. You need to select the export version from the dropdown menu.

After exporting, run the command /noppes dialog reload

### Versions

There are four versions the editor can export to. 
Pre 1.7.10, 
1.7.10, 
CustomNPCs+, 
and 1.12.2+

There have been no changes to the dialog format since 1.12, so this version will work for everything up to 1.20.4

#### Technical Information

Pre 1.7.10: Dialog jsons did not have quotes around the keys in the JSON file.

1.7.10: There are no scoreboard availability options.

CustomNPCs+: Has extra options for visuals, spacing, and images.

1.12.2: Exports scoreboard options

**Versions 1.6 and below used .dat files to save dialog. This editor cannot work with those versions**



### Category Options


| Option           | Description                                                                                                                                                |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Reimport         | Deletes the .ydec file and reimports the dialog json, as if this category has never been loaded                                                            |
| Scan For Changes | If changes have been made to the dialog without the editor, this *attempts* to find those changes, and update the dialog nodes / create new ones if needed |
| Reindex IDs      | Gives all the dialogs in this category new IDs, starting from the current highest id. This can be useful if you have conflicting IDs.                      |

