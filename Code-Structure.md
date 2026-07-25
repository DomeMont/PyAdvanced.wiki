# pick_a_part_ui()
Contains all UI elements for the app using Autodesk Maya commands: textField, optionMenuGrp, treeView and buttons.

# Button Press Functions
* add_part()
* create_guides()
* create_rig()
* delete_confirm()
* delete_part_hierarchy()
* delete_guides()
* delete_rig()

## add_part()
Gets the item in the option menu and executes add_to_hierarchy() to add it to the view tree, if it isempty it adds the Main part and the selected part.

## create_guides()
Gets the items in the tree view, goes through them and executes the corresponding function for each item. It looks for keywords in the items ('Arm', 'Leg') so even if you change the names in the tree view the items should mantain this for it to work.

## create_rig()
It executes two functions:
* create_main_part()  That creates two main controls under a group of the name input in the text field or under 'Main' if it's left empty.
* create_parts()  Similar to create_guides(), gets the items in the tree view, goes trough them and executes the corresponding function for each item. 
All the rig components are under put under the Main group or under the second main control.

## delete_confirm()
Args:
    step (str): Stage of the system creation (part, guide, rig)

When using any of the delete buttons it shows us a pop-up to confirm the deletion of the stage we are in. And depending of it it can execute 3 functions:
* ### delete_part_hierarchy()
    It looks for selected items in the tree view and removes them.
* ### delete_guides()
    Deletes the group containing all the created guides.
* ### delete_rig()
    Deletes all the rig components

# Process functions
* get_items_hierarchy()
* create_limb_guide()
* create_main_part()
* create_skeleton()
* create_limb()
* create_limb_fk()
* create_limb_ik()
* fkik_blend() 
* create_custom_controls()

## get_items_hierarchy()
Goes through the tree view and gets all its children, saving them in a list. Used through the script to keep the list updated in case the tree view items undergo changes.

## create_limb_guide()
> Args:
>     part (str): The selected part (Arm, Leg)
>     nr_guides (int): The number of guides that are created
>     tr (int): Direction in which the guides will be created. Defaults to (10,0,0).

Used under create_guides(), from where it gets the name of the part from the view tree, the number of guides it should create, and the distance and direction each one should move when creating the guide chain all under a group.
Since it's for limbs it also creates a single guide under the group to be used as the guide for the pole vector in an IK system.

## create_main_part()
Creates 2 controls under a group that uses the text field input. The color and sizes of the controls are defined here.

## create_skeleton()
> Args:
>     or_j (str): Joint orientation
>     sec_axis (str): Secondary axis orientation

Takes into account the list of guides that exist and creates a joint chain using the guide positions. Then saves them under a group.

## create_limb()
> Args:
>     custom_name (str): The added str in case the name part was edited
>     part (str): The selected part (Arm, Leg)

Uses the part to determine the list of names that will be used:
    Arm: Shoulder, Elbow, Wrist, EndHand
    Leg: Hip, Knee, Ankle, EndFoot
Then executes create_skeleton() for each system (main, FK, IK) and renames the joints according to each one. Puts the joint group under the Main group and the executes the following functions using custon_name as anything that was changed in the item name in the tree view and part to look for the keywords for Arm and Leg:

* ### create_limb_fk()  
Creates a control for each joint except the last one, positions them, makes a parent constraint and creates the hierarchy. It also creates a stretch system using nodes and adding the Stretch attribute.
* ### create_limb_ik()  
Creates the control names, the controls, positions them and creates the hierarchy. Then makes the IK from the first to the second to last joint using variables that determine the names, adds the IK Handle under the hierarchy and parent constraint the controls to the joints.
* ### fkik_blend()  
Creates a FK / IK switch. First creates a list for each joint chain, names the control using the custon_name and part args. Adds the attribute and using a blend color node for translation and rotation for each joint connects the switch system. Then connects the visibility of the items to toggle between controls.

## create_custom_controls()
> Args:
>     shape (str): Shape to create
>     ctl_name (str): Name of the control
>     s (float, optional): Size of the control. Defaults to 1.25

Creates personalized controls using if else statements to define the desired shape:
* cube
* cone
* lever
* sphere
* circle
Like this we can reuse a pre established shape and create them under the desired groups based in the group_layers list

