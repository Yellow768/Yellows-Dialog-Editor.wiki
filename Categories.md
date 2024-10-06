Dialogs are organized by categories. In the mod, a category is simply a folder inside the customnpcs/dialogs directory of the world that contains all the dialog json files.

Yellow's Dialog Editor saves dialog trees and .ydec files by their category

The categories panel is located on the left side of the editor. It can be viewed at any time by hovering the mouse on the left side of the screen. It displays all the dialog categories in the current world, and allows the user to switch which dialog tree they are working on.

![Category Panel](https://github.com/user-attachments/assets/ead947a2-b159-4a42-b3d4-58a310f8e6e7)



**Create Category** creates a new folder in the customnpcs/dialog directory of that world, and switches the dialog editor to that new category.

**Search** allows the user to filter the categories in the panel.

The categories listed in the panel are indexed from the current world's customnpcs/dialogs directory

Clicking on a category, the editor will search for a .ydec file. If one is found, it loads the .ydec file and creates all the nodes.

If none is found, it will  import every numerical .json file (such as 123.json), and ask the user to select a starting dialog. Clicking one will set that dialog as the root, creating a dialog node for it first, and then building the tree outwards.

**Right clicking** a category will reveal a menu, with many options to manage the category.
![Category Dropdown Menu](https://github.com/user-attachments/assets/7c3b6ec4-a825-4558-860b-8d41286e7ccc)


| Option               | Operation                                                        |
| -------------------- | ---------------------------------------------------------------- |
| Rename               | Rename the category folder                                       |
| Duplicate            | Duplicate the category folder, including dialogs                 |
| Reimport Category    | Delete the .ydec file and reimport all the dialog json files.    |
| Delete               | Delete the entire category folder.                               |
| Open In File Manager | Opens the customnpcs/dialogs/{category} folder in your OS's file |
| Cancel               | Closes the dropdown menu                                         |
