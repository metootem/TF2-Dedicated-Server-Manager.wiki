# This wiki page will explain what you can do with the Configs tab.
## 1. The layout
Let's go over the objects and buttons available in the first view.<br>
<br>
![image](https://github.com/user-attachments/assets/106fb6c0-fd57-48b9-9176-d1cc27a5a0d5)
### _1a._ Config file browser.<br>
You can select a config file from ServerFolder/Server/tf/cfg to edit. The circle arrow button to the right refreshes the list.<br>
### _1b._ Row of utility buttons.<br>
From left to right we got:<br>
- ![](https://github.com/metootem/TF2-Dedicated-Server-Manager/blob/main/resources/Icons/Add.svg) Add a new line to the config data table. Disabled when selected config file is motd.
- ![](https://github.com/metootem/TF2-Dedicated-Server-Manager/blob/main/resources/Icons/Remove.svg) Remove the selected line from the config data table. Disabled when selected config file is motd.
- ![](https://github.com/metootem/TF2-Dedicated-Server-Manager/blob/main/resources/Icons/Save.svg) Save the edited config file.
- "**Clear**" Clear the ENTIRE config data table.
- "**Load Maps**" A special button, which is dependant on the edited config file.<br>
**Mapcycle:** loads all .bsp files from ServerFolder/Server/tf/maps into the config data table. Doesn't duplicate existing ones.
- ![](https://github.com/metootem/TF2-Dedicated-Server-Manager/blob/main/resources/Icons/Find.svg) Find a specified value from the first column. Disabled when selected config file is motd.
- ![](https://github.com/metootem/TF2-Dedicated-Server-Manager/blob/main/resources/Icons/NewFile.svg) Create a new config file. You will be prompted to give it a name and select either .cfg or .txt file type.
- ![](https://github.com/metootem/TF2-Dedicated-Server-Manager/blob/main/resources/Icons/ReloadFile.svg) Reload the currently edited config file. **This will remove all unsaved changes.**
- ![](https://github.com/metootem/TF2-Dedicated-Server-Manager/blob/main/resources/Icons/OpenFile.svg) Open the file in your native text editor.
### _1c._ Config data table.
This is where all the data from selected confir file will be loaded.<br>
There are 3 different versions of the config data table dependant on the selected config file:<br>
<br>
**Mapcycle:** Data table with only one Column (Map)<br>
<br>
**Motd:** Multi-line text editor.<br>
<br>
**Default:** Data table with two columns: ConVar and Value.<br>
- **ConVar** is short for console variable, for example: sv_password or sv_cheats.<br>
You can create a "parent ConVar", which is mainly used for sorting. Those are prevalent in server.cfg.<br>
The ConVar has to start and end with "//", while also being longer than 4 characters.<br>
After that you can select your new "parent ConVar" when creating a normal one.<br>
In some config files you may find in the config data table a "//" Convar, hovering your mouse over that will likely reveal an explanation about this config file.<br>
Hovering over ConVars can show their own comment.<br>
- **Value**, as it suggests is the value of the ConVar.
## 2. The special button.
wip.