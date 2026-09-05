# UI_PickAPArt
The UI was created in Qt Designer.

``` python
import os 
import sys 
import json
import importlib

CURRENT_PATH = os.path.dirname(__file__)
TITLE = os.path.splitext(os.path.basename(__file__))

sys.path.append(CURRENT_PATH)
json_path = f'{CURRENT_PATH}\config.json'

from Qt import QtWidgets, QtGui, QtCore, QtCompat  
from maya import cmds

import PickAPart as pick
```
## Variables
* Making use of the config.json we determine desired nomenclature for groups, controls and offsets

``` python
prefix_grp = data['prefix']['group']
prefix_ctl  = data['prefix']['control']
prefix_off  = data['prefix']['offset']
```
## class UI()
Loads the .ui, takes the window title and closes the window if one is already open.
Connects the signals to its corresponding buttons via functions

### def btn_add_part(self):
* Takes the item in the combo box and adds it to the view tree for easy visualization and editing.
* If a item is selected in the view tree the added Part will go under it in the hierarchy.
* All the Parts are accompanied with a version (ex: 00) so there is no naming conflict if more than one of the same part is added.

### def btn_parent_part(self):
* Requires at least 2 selected items in the view tree.
* All selected items will go under the last selected one in the hierarchy

### def delete_confirm(self, step):
* Pop up for all delete options
* step defines which of the following functions it executes:
    * self.btn_delete_part()
    * pick.delete_guides(self.GUIDES)
    * pick.delete_rig(self.GRP_ALL)

### def get_items_hierarchy(self, parent):
* Gets all the items currently in the view tree by row
* Returns them as a list

### def btn_create_guides(self):
* Creates locators to be used as guides according to the Parts present in the view tree

### def btn_create_rig(self):
* Creates the rig according to the guides
* Gets the name from the line edit to be used as the MAIN_NAME
* Creates all the required names for groups and controls
* Gets the control size
* It passes the required arguments to the PickAPart module
``` python
pick.create_rig(self.GUIDES, self.MAIN_NAME, self.GRP_ALL, CTRL_GLOBAL, CTRL_MAIN, GRP_SKELETON, 
                GRP_RIG, self.all_parts, CTRL_SIZE)
```
## Start
### def load():
```python
def load():
    global main_widget
    main_widget = UI()
load()
```