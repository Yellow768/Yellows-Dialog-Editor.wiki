
### **Does this work for xyz version?**

The editor works for all versions since 1.7.2.

The editor is simply an abstraction to the process of creating .json files for the mod. There have been very few changes to the dialog format         between versions, and none since 1.12.2.

Before 1.7.2, dialogs were saved in a .dat file. This editor cannot work with those versions.

----

### **My dialog isn't showing up!**

Make sure you clicked **export** and NOT **save**. Save creates the .ydec file for the editor. Export creates the json files needed for the mod.

In addition, make sure you've ran the command /noppes dialog reload.

The mod keeps a cache in memory of all the dialogs, it will not see any changes until this command is run.

---

### **Can I do XYZ with dialogs?**

The editor is capable of setting any options that can be made in the in-game editor. No setting has been forgotten or skipped over.

---

### **How do I use the CustomNPCs + Settings?**

You must enable them in the Editor Settings.

---

### **Can I connect a response to a dialog outside the category?**

Yes, by setting the ID in the ID spinbox on the response node.

---

### **Why can't I connect two dialogs to a response node?**

The editor is an abstraction of how dialogs work in CustomNPCs.

Responses are a part of dialogs, they are editable by clicking "Dialog Options" in the mod's GUI. They are also saved inside of the dialog's json file.

Because of this, you cannot export a standalone response, and you can't share them between dialogs. They are a part of the dialog they come from.

---

### **I found a bug, how do I report it?**

Of course! Please do! You may either message me on Discord (I frequent Hank's server and the official CustomNPCs server), or leave a report on the GitHub.

---

### **I found an error in my language**

Yes. Unfortunately, I only speak English and a little bit of Spanish. The translations were done by Google Translate.

If you would like to help translate, please message me, or leave an issue on the GitHub!

---


### **Can the editor make quests/factions/other thing?**

No, the intention of the editor was to simplify the process of creating dialog trees. I personally do not find the process of creating quests / factions to be tedious enough to warrant programming that functionality into the editor.



