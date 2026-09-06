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

### guide_creation()
_def guide_creation(self, color, translation, origin, mirror):_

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

### pole_vector()

_def pole_vector(self, color_pv):_
Creates a guide for the pole vector control and parents it to the first guide of the limb.

## class SpineGuide(Guides):
* Contains the information needed for the guides of a spine.
* Has the Mirror attribute set to Off by default.

## class NeckGuide(Guides):
* Contains the information needed for the guides of a neck.
* Has the Mirror attribute set to Off by default.

# Guide Creation
### create_guides()
_def create_guides(MAIN_NAME, GUIDES, all_parts):_

* Creates the guides for each part in the view tree under their own group and adds them to a main guide group.
* If a new Part is added and the function is executed again only the new ones will be created and the old ones remain since it cheeks for the guides in the scene before creating them.

> Args:
>     MAIN_NAME (string): Name input by the user
>     all_parts (list): List of all the Parts in the view tree

### delete_guides()
_def delete_guides(GUIDES):_

Looks for the main guide group and deletes it


# class Skeleton:
* Contains all the variables and functions to create a joint chain and duplicate it for the systems the rig needs (FK, IK, IK Spline)
* Initializes by getting information from the config.json as the class Guide. Defines the names to be used by the joints, controls and groups/
* Defines the side to be used in the names by checking the X translation of the first guide. 
    * If the value is 0 = Center
    * If the value is positive = Left
    * If the value is negative = Right

### create_skeleton()
_def create_skeleton(self):_

Creates a joint chain based in the existing Part guides, renames them to use the correct prefix and groups them

### duplicate_skeleton()
_def duplicate_skeleton(self):_

Duplicates the previously created skeleton taking the defined joint in each subclass as the starting point.
It duplicates the skeleton according to the determined number of systems (IK, FK, IK Spline) and renames them accordingly.

## class Rig(Skeleton):
Contains base variables and functions for the different systems: FK, IK and a switch between them or a IK Spline.

* Initializes by getting information from the config.json. Defines the names of all the required groups:
    * All controls, controls FK, controls IK, controls IKS, Rig.

### create_fk()
_def create_fk(self, CTRL_SIZE_CM):_

* Creates a control for each joint except the last one, positions them, makes a parent constraint.
* It also creates a stretch system using nodes and adding the Stretch attribute by connecting this attribute to the translation X in the offset of the following control in the hierarchy.

### create_ik()
_def create_ik(self, CTRL_SIZE_CM):_

* Defines the control names and creates them
* Positions the controls and creates the hierarchy. If the Part is a Leg, the IK control is oriented to the world.
* Then creates the IK from the first to the second to last joint, adds the IK Handle under the hierarchy and parent constraint the controls to the joints.
* If a pole vector guide exists it creates its control and changes the solver from a Single Chain to Rotate Plane

### fkik_blend()
_def fkik_blend(self, CTRL_SIZE_CM):_

* Creates a FK / IK switch with its corresponding attribute: FK_IK
* The control follows the start of the system via parent constraint
* Creates a blend color node for rotation and translation for each joint, connecting the Ik anf FK joint to the node.
    * Connects the switch control to the first blend color nodes.
    * And then connects each blend color to the next one.
    * Connects the switch control to the visibility of the groups that contain each of the system controls, so it just shows one system at a time.

### create_ik_spline()
_def create_ik_spline(self, CTRL_SIZE_CM):_

* Defines the names for the controls, curve and IK Spline.
* Position the controls based on the curve points.
* Adds joints under each control and skins them to the curve.

### connect_skeletons()
_def connect_skeletons(self, main_skeleton, sec_skeleton, axes=['X', 'Y', 'Z'], attrs=['translate', 'rotate']):_

Creates a direct connection between two skeletons, only connects the input attributes and axes
> Args:
>        main_skeleton (list): The principal skeleton that will be used for skinning
>        sec_skeleton (list): The secondary skeleton mainly used for the rigging system
>        axes (list, optional): Axes that will be connected. Defaults to ['X', 'Y', 'Z'].
>        attrs (list, optional): Attributes that will be connected. Defaults to ['translate', 'rotate'].

### create_twist()
_def create_twist(self, joints_iks, controls_IKS, ikHandle):_

* Creates and position a locator in the top and base IK Spline controllers with translation in -z.
* Enables the twist in the IK Handle, sets the world type and adds the locators names.
        
### create_hybrid_system()
_def create_hybrid_system(self, joints_iks, offsets_IKS, CTRL_SIZE_CM):_

* Creates FK controllers to be used with the IK Spline system.
* In the case of the neck it adds 3 controllers instead of 2.
* The controllers are positioned according to the IK spline curve.
* The new controllers are integrated in the IK Spline hierarchy.

### mirror_rig()
_def mirror_rig(self):_

* Takes the base guide to look for the Mirror attribute .
* Gets the parents of the groups that will be duplicated.
* Determines the nomenclature for the new side.
* Duplicates the skeleton and control groups with its connections, groups them and scales x to -1.
* Renames the duplicates.
* Integrates them to the hierarchy.

### change_ctrl_color()
_def change_ctrl_color(self, group):_

* Checks the color of the curves under the input group and changes them to a different one

## class LimbSkeleton(Rig):
Contains the information needed for the rigging system of limbs(arms and legs), saves the pole vector guide to use its position but deletes it to be able to create the rigging systems.

> Args: Rig (class): Creates the required rigging systems

* Determines the bend joint: Elbow / Knee, the IK_FK Switch position and the secondary axis for the joint orientation.
* Defines this information differentiating 'Arm' from 'Leg'

Executes:
* self.create_skeleton()
* self.duplicate_skeleton()
* self.create_fk(self.CTRL_SIZE_CM)
* self.create_ik(self.CTRL_SIZE_CM)
* self.fkik_blend(self.CTRL_SIZE_CM)

* In the case or the Arm it creates a clavicle control and integrates it to the hierarchy

* self.mirror_rig()

## class SpineSkeleton(Rig):
In its case it executes:
* self.create_skeleton()
    * And then changes the root joint orientation so it is oriented to world
* self.duplicate_skeleton()
* self.create_ik_spline(self.CTRL_SIZE_CM)

* It creates 2 new controls for the Spine: the hip and the center of gravity
* Integrates the IK Spline controls under them.
* Groups them and adds them to the Main control.

## class NeckSkeleton(Rig):
It executes:
* self.create_skeleton()
* self.duplicate_skeleton()
* self.create_ik_spline(self.CTRL_SIZE_CM*0.5)

Since all the control are already created it just groups them and adds them to the Main control

# Rig Creation
### create_rig()
def create_rig(GUIDES, MAIN_NAME, GRP_ALL, CTRL_GLOBAL, CTRL_MAIN, GRP_SKELETON, GRP_RIG, all_parts, CTRL_SIZE):

> Args:
>     MAIN_NAME (string):    Name input by the user. Default: 'Main'
>     GRP_ALL (string):      Name of the group containing all elements of the rig
>     CTRL_GLOBAL (string):  Name for the principal control
>     CTRL_MAIN (string):    Name for the secondary control
>     GRP_SKELETON (string): Name of the skeleton group
>     all_parts (list):      List containing all parts from the view tree
>     CTRL_SIZE (int):       Defines the size of all controls. Default 35(cm)

* Uses pre-established names to organize the rig items.
* Defines the size of the controls.
* Executes:
    * _create_main_part(MAIN_NAME, GRP_ALL, CTRL_GLOBAL, CTRL_MAIN, CTRL_SIZE_CM)_
      Creates the two Main controls, the main group and organizes them.
    * _create_parts(MAIN_NAME, GRP_ALL, CTRL_MAIN, GRP_SKELETON, GRP_RIG, all_parts, CTRL_SIZE_CM)_
      Creates each Part existing as guides in the view tree, their required groups and integrates them in the hierarchy.

### delete_rig()
_def delete_rig(GRP_ALL):_

Deletes the Main group containing all the rig items and deletes al blend color nodes by preffix


# CUSTOM CONTROLS
### create_custom_controls()
_def create_custom_controls(shape, ctl_name, s=1.25, normal=(1, 0, 0), color=5):_

Creates the controls required for the different systems, easy way to reuse shapes, define its name, size, direction and color.

> Args:
>     shape (str): Shape to create
>     ctl_name (str): Name of the control
>     s (float, optional): Size of the control. Defaults to 1.25.

* At the moment the available shapes are:
    * cube
    * cone
    * lever
    * double_circle
    * flat_lever
    * sphere
    * circle
* After its creation it changes its color and makes sure that the pivot is at the world center
* It also groups the control under a chain of groups that will be useful for future rigging systems:
    * offset
    * group
    * auto
    * control 



