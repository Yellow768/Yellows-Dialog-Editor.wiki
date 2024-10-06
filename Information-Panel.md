
The Information Panel displays the settings for the currently selected dialog node, or the last selected dialog node if multiple nodes are selected.

The information panel can be revealed/hidden by clicking the center-left arrow button.

![Information Panel](https://github.com/user-attachments/assets/2552a69a-83ae-48ba-bc84-09fa76e4edea)


---
## General


The top displays the dialogs title, along with the index of the [[dialog node|Dialog Editor#Dialog Node]].


The text box is the actual text content of the dialog. Editing the text here will also update the node in the tree view.

#### Visual Options

**Base Mod Options**

| Field             | Description                                                                            |
| ----------------- | -------------------------------------------------------------------------------------- |
| Hide Npc          | Is the NPC's model displayed when the player is reading the dialog                     |
| Show Dialog Wheel | Are response options displayed in a list, or shown in a Mass Effect-like radial wheel. |
| Disable Using Esc | Can the player exit the dialog by pressing Esc                                         |

**CustomNPCs+ Only** (Must Enable CustomNPCs+ Options in [[Editor Settings]])


| Field                                | Description                                                                                                             |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| Darken Screen                        | Does the background have a transparent black layer                                                                      |
| Render Type                          | Is all the text instantly on screen, or is each character gradually rendered in sequence. Can be "Instant" or "Gradual" |
| **Render Type Gradual** : Text Sound | The sound played for each character                                                                                     |
| **Render Type Gradual** : Text Pitch | The pitch of the sound played for each character                                                                        |
| Show Previous Dialog Blocks          | Does the dialog history remain on screen, or does each option clear previous text, only showing the current dialog      |
| Show Response Options                | Are response options visible                                                                                            |
| Dialog Color                         | The color of the entire dialog text                                                                                     |
| Title Color                          | The color of the speakers name                                                                                          |


##### Presets

Presets allow you to save the dialogs visual settings, and easily apply them to other dialogs. You can also set a default preset in Editor Settings

These presets apply to the options in General > Visual Settings only

| Field                 | Description                                                                                                                                                                                                                                                                                             |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Preset Drop Down Menu | Choose the preset for this dialog                                                                                                                                                                                                                                                                       |
| Update Preset         | Update the preset to use the current selected dialog's settings.                                                                                                                                                                                                                                        |
| Remove Preset         | Delete this preset from the editor.                                                                                                                                                                                                                                                                     |
| New Preset Text Field | Text field to set the name of a new preset                                                                                                                                                                                                                                                              |
| Add Preset            | Create a new preset with the settings of the current dialog, with the name set in the New Preset text field                                                                                                                                                                                             |
| Link                  | Forces the dialog to **always** use preset settings. Selecting a preset will update the dialogs settings, but they are free to be changed afterwards without affecting the preset. Enabling **Link** will disable editing the visual options, and will automatically update them if the preset changes. |

##### Sound and Command

| Field           | Description                                                                   |
| --------------- | ----------------------------------------------------------------------------- |
| Sound File      | Type in the name of the sound you want to be played when this dialog is read. |
| Console Command | Type in the command you want to run when the dialog is read                   |


##### Faction Changes

Changes to the player's faction points when this dialog is read

| Field          | Description                                                                                                                |
| -------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Select Faction | A button that opens a dropdown menu of all factions in the world. Choosing a faction here will automatically update the ID |
| ID             | The id of the currently chosen faction. Can be manually set.                                                               |
| Points         | The amount of points to add to the player for this faction. Can be a negative number                                       |



##### Start Quest

The quest to start when this dialog is read

| Field        | Description                                                                                                                                                                                          |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Select Quest | Opens dropdown menu of all quest categories in the world. Selecting a category will change the menu to show all quests in that category. Selecting a quest here will automatically change the ID<br> |
| ID           | The id of the currently chosen quest. Can be manually set.                                                                                                                                           |
| X            | Unselects the quest, meaning no quest will be started when reading this dialog.                                                                                                                      |

---
## Availability

The conditions the player must meet in order to be able to read this dialog

#### Quest Availabilities

The conditions the player must have with these quests.

| Field | Description                                                                                                                                                                                                                                                                       |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| When  | The left-most button. Can be "Always" "After" "Before" "When Active" "When Not Active" or "Completed"<br><br>"Always" means that this option isn't considered.<br>"Completed" means that the quest's objective has been fulfilled, but it hasn't been turned in for a reward yet. |
| Quest | Select which quest this is regarding. Opens a dropdown menu of all quest categories in the world. Selecting a category updates the menu to all quests in that category. Selecting a quest automatically updates the ID                                                            |
| ID    | The id of the currently selected quest. Can be set manually                                                                                                                                                                                                                       |

#### Dialog Availabilities

The condition the player must have with these dialogs.

| Field  | Description                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| When   | The left-most button. Can be "Alwats" "Before" "After"                                                                                                                                                                                                                                                                                                                                                                               |
| Dialog | Select which dialog this is regarding. Clicking the button will close the information panel and put the editor into "Selecting Dialog for Availability Mode".<br><br>In this mode, the user needs to double click a dialog node in order to select it. The user can also change categories. Once a node is double clicked, the user is returned to this menu for this dialog.<br><br>Selecting a dialog automatically updates the ID |
| ID     | The id of the currently selected dialog. Can be set manually.                                                                                                                                                                                                                                                                                                                                                                        |

#### Faction Availabilities

The conditions the player must meet for these factions

| Field             | Description                                                                                                                           |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Select Faction    | Which faction this is regarding. Opens a dropdown menu of all factions in the world. Selecting a faction automatically updates the ID |
| Stance Comparison | The type of comparison to check the player's current stance. Can be "Always", "Is", or "Is Not"                                       |
| Stance            | The stance to check compare against the player's current stance. Can be "Friendly" "Neutral" or "Unfriendly"                          |
| ID<br>            | The id of the currently selected faction. Can be manually set.                                                                        |

e.g

Is Friendly means the player must have a friendly stance

Is Not Unfriendly  means the player must not have the unfriendly stance, they can either be Neutral or Friendly.

#### Scoreboard Availabilities

The scores the player must have

| Field                 | Description                                                                                              |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| Objective Name        | The name of the scoreboard objective                                                                     |
| Comparison            | The type of comparison to make for the player's score. Can be "Smaller Than", "Equals", or "Bigger Than" |
| Value                 | The value we are comparing for the players current score.                                                |

e.g

Test Equals 1 | The player must have exactly 1 point in the objective Test
Test Bigger Than 2 | The player must have more than 2 points in the objective Test

#### Extras

| Field                | Description                                                    |
| -------------------- | -------------------------------------------------------------- |
| Time                 | The time of day it must be. Can be "Always", "Day", or "Night" |
| Minimum Player Level | The minimum level the player must be.                          |


---
## Mail

The mail to be sent to the players mailbox upon reading this dialog

| Field        | Description                                                                                                                                                                                                                                                          |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sender       | The name of the sender for the letter. Does not need to be a real player's name<br>                                                                                                                                                                                  |
| Subject      | The subject line of the letter.                                                                                                                                                                                                                                      |
| Text         | The text of the actual letter. It will appear with the written book GUI.                                                                                                                                                                                             |
| Page         | The current page of the text editor. Left and Right arrow buttons change the page, **Delete** deletes the page                                                                                                                                                       |
| Select Quest | Opens dropdown menu of all quest categories in the world. Selecting a category will change the menu to show all quests in that category. Selecting a quest here will automatically change the ID<br><br>When the mail is read, this quest is started for the player. |
| ID           | The id of the currently chosen quest. Can be manually set.                                                                                                                                                                                                           |
### Item Slots

These items are sent to the player, attached to the letter.

| Field           | Description                                                                                                                                                                                                                                                                                                       |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Item ID         | The item id for the item. Such as "minecraft:diamond_sword"<br>This value is ignored if anything is written in **Custom NBT Data**                                                                                                                                                                                |
| Count           | How much of this item                                                                                                                                                                                                                                                                                             |
| Custom NBT Data | For more complex items, such as those with custom names or attributes.<br><br>You are intended to copy and paste NBT data into here from an item generator. Include the item's ID, as the value above is ignored.<br><br>If copy and pasted from mail data in the dialogs json file, do NOT include the slot tag. |


---



# CustomNPCs+ Only

These options are only available for Kamkeels addon CustomNPCs+ for 1.7.10

To use these options, enable them in [[Editor Settings]]

---
## Spacing

How elements of the dialog are arranged

| Field            | Option                                                                                                                                                                                                                            |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Title Position   | Where does the speakers name appear. Can be "Text", "Fixed", or "Option"<br><br>Text: Default. Title appears next to dialog<br>Fixed: Title appears in the corner of the screen<br>Option: Title appears next to response options |
| Alignment        | Is the title aligned to the bottom or top of the title position                                                                                                                                                                   |
| Width and Height | The width and height margins of the dialog text                                                                                                                                                                                   |
| Text Offset      | Offset text position                                                                                                                                                                                                              |
| Tittle Offset    | Offset speakers name position                                                                                                                                                                                                     |
| Option Offset    | Offset response options                                                                                                                                                                                                           |
| Option Spacing   | The width and height margins of the response options                                                                                                                                                                              |
| NPC Offset       | Offset NPC position                                                                                                                                                                                                               |
| NPC Scale        | Scale of NPC model                                                                                                                                                                                                                |
##### Presets

These presets apply to spacing only.

| Field                 | Description                                                                                                                                                                                                                                                                                             |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Preset Drop Down Menu | Choose the preset for this dialog                                                                                                                                                                                                                                                                       |
| Update Preset         | Update the preset to use the current selected dialog's settings.                                                                                                                                                                                                                                        |
| Remove Preset         | Delete this preset from the editor.                                                                                                                                                                                                                                                                     |
| New Preset Text Field | Text field to set the name of a new preset                                                                                                                                                                                                                                                              |
| Add Preset            | Create a new preset with the settings of the current dialog, with the name set in the New Preset text field                                                                                                                                                                                             |
| Link                  | Forces the dialog to **always** use preset settings. Selecting a preset will update the dialogs settings, but they are free to be changed afterwards without affecting the preset. Enabling **Link** will disable editing the visual options, and will automatically update them if the preset changes. |

---
## Images

Images to be displayed on the dialog

| Field                           | Description                                                                                                                                                      |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Side Bar                        | This displays all images of the dialog, organized by ID<br><br>Press + to add a new image. Press - to remove the currently selected image                        |
| ID                              | The ID of the current image                                                                                                                                      |
| Texture                         | The resource location of the image. e.g "minecraft:textures/item/diamond.png"                                                                                    |
| Position                        | Position of image                                                                                                                                                |
| Width and Height                | Width and Height                                                                                                                                                 |
| Offset                          | Offset of position                                                                                                                                               |
| Scale                           | Scale of image                                                                                                                                                   |
| Alpha                           | Transparency of image                                                                                                                                            |
| Rotation                        | Rotation                                                                                                                                                         |
| Color                           | Color overlaid on the image                                                                                                                                      |
| Type                            | Where is this image displayed. <br><br>- Screen: Displayed on entire screen<br>- Text: Displayed within dialog text<br>- Option: Displayed within dialog options |
| **Type Option**: Selected Color | Color overlaid on image when selected                                                                                                                            |
| **Type Screen:** Alignment      | Which corner is the image aligned to.                                                                                                                            |
