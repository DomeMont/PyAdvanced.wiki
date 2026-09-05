# PickAPart
Contains all the classes and functions that will create the actual guides and rig in Maya
Makes us of the config.json to define how the Parts, controls, joints and systems will be called

``` python
import os 
import sys 
import json
from maya import mel
from maya import cmds

CURRENT_PATH = os.path.dirname(__file__)
sys.path.append(CURRENT_PATH)
json_path = f'{CURRENT_PATH}\config.json'
```
## Decorator
* Let's us know if a process started and finalized successfully 
```python
@print_process
```
# class Guides:
Contains the base variables and function to create a chain of locators under a group that will be used as guides per Part.
It initializes by defining the group prefix, the names that will be used according to the current Part, a base translation and the group under which the guides will be present in the scene.

``` python
    def __init__(self):
        self.prefix_grp = data['prefix']['group']
        self.sections    = data['parts'][self.part]           
        translation = (0, 0, 0)

        self.guide_grp_name = f'{self.prefix_grp}Guides_{self.part}{self.name}'
```

### def guide_creation(self, color, translation, origin, mirror):
Creates a locator to be used as guide for each existing item in value of the corresponding part (config.json).

> Args:
>     color (int): Defines the color of the guides
>     translation (int, int, int): Defines how much the guides will move compared to its parent
>     origin (int, int, int): Sets the point of origin of the first guide
>     mirror (bool): Defines if the Part mirror will be created

> Returns:
>     list: All the created guides as a list.

## class LimbGuide(Guides):
* Contains the information needed for the guides of limbs(arms and legs), and has an extra function for the pole vector.
* Differentiates by 'Arm' or 'Leg' to determine its origin position, direction of the next guide and position of the pole vector control.
* Has the Mirror attribute set to On by default.

### def pole_vector(self, color_pv):
Creates a guide for the pole vector control and parents it to the first guide of the limb.

## class SpineGuide(Guides):
* Contains the information needed for the guides of a spine.
* Has the Mirror attribute set to Off by default.

## class NeckGuide(Guides):
* Contains the information needed for the guides of a neck.
* Has the Mirror attribute set to Off by default.

### def create_guides(MAIN_NAME, GUIDES, all_parts):
* Creates the guides for each part in the view tree under their own group and adds them to a main guide group.
* If a new Part is added and the function is executed again only the new ones will be created and the old ones remain since it cheeks for the guides in the scene before creating them.

> Args:
>     MAIN_NAME (string): Name input by the user
>     all_parts (list): List of all the Parts in the view tree

### def delete_guides(GUIDES):
Looks for the main guide group and deletes it

# class Skeleton:
* Contains all the variables and functions to create a joint chain and duplicate it for the systems the rig needs (FK, IK, IK Spline)
* Initializes by getting information from the config.json as the class Guide. Defines the names to be used by the joints, controls and groups/
* Defines the side to be used in the names by checking the X translation of the first guide. 
    * If the value is 0 = Center
    * If the value is positive = Left
    * If the value is negative = Right

### def create_skeleton(self):
Creates a joint chain based in the existing Part guides, renames them to use the correct prefix and groups them

### def duplicate_skeleton(self):
Duplicates the previously created skeleton taking the defined joint in each subclass as the starting point.
It duplicates the skeleton according to the determined number of systems (IK, FK, IK Spline) and renames them accordingly.

## class Rig(Skeleton):
Contains base variables and functions for the different systems: FK, IK and a switch between them or a IK Spline.

* Initializes by getting information from the config.json. Defines the names of all the required groups:
    * All controls, controls FK, controls IK, controls IKS, Rig.

### def create_fk(self, CTRL_SIZE_CM):
* Creates a control for each joint except the last one, positions them, makes a parent constraint.
* It also creates a stretch system using nodes and adding the Stretch attribute by connecting this attribute to the translation X in the offset of the following control in the hierarchy.

### def create_ik(self, CTRL_SIZE_CM):
* Defines the control names and creates them
* Positions the controls and creates the hierarchy. If the Part is a Leg, the IK control is oriented to the world.
* Then creates the IK from the first to the second to last joint, adds the IK Handle under the hierarchy and parent constraint the controls to the joints.
* If a pole vector guide exists it creates its control and changes the solver from a Single Chain to Rotate Plane

### def fkik_blend(self, CTRL_SIZE_CM):
* Creates a FK / IK switch with its corresponding attribute: FK_IK
* The control follows the start of the system via parent constraint
* Creates a blend color node for rotation and translation for each joint, connecting the Ik anf FK joint to the node.
    * Connects the switch control to the first blend color nodes.
    * And then connects each blend color to the next one.
    * Connects the switch control to the visibility of the groups that contain each of the system controls, so it just shows one system at a time.

### def create_ik_spline(self, CTRL_SIZE_CM):

