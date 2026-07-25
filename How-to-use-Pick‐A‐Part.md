# Pick-A-Part

Pick-A-Part is a tool that uses different Parts (modules) for the creation of a rig in Autodesk Maya.

It will consist of the following Parts that can be added individually:	

* Spine
* Neck
* Limbs: Arms and Legs
* Hand
* Feet

_In the case that your rig requires extra of the same Part, they can be added by changing the name of the existing Part._

> **_At the moment only the limb Parts are available with a simple IK / FK system with a switch control._**

## How to use

For now yo can open the PickAPart.py module in maya and execute it. Upon launching the tool, we are presented with this window:

<img width="327" height="314" alt="UI Start" src="https://github.com/user-attachments/assets/c415ffd1-36c5-4ee3-ab49-44878f8fb93c" />


1. We start by writting the name of the group that will contain our rig.

    <img width="329" height="89" alt="Add Main name Crop" src="https://github.com/user-attachments/assets/8ac39a95-f856-45cb-aebf-e58d3c5317ae" />

2. In the left drop down menu we can choose the Part that will be added.

    <img width="326" height="314" alt="Drop Down Part Menu" src="https://github.com/user-attachments/assets/9502c01a-077d-4509-93ac-d12359b02af7" />

3. With the **"Add Part"** button we add the selected Part to the hierarchy down below.

    <img width="328" height="312" alt="Add selected part" src="https://github.com/user-attachments/assets/2b4f6114-9886-4fab-ace0-6be5d0e4f681" />
    <img width="327" height="312" alt="Added Part in hierachy" src="https://github.com/user-attachments/assets/4d637cd0-3046-4b42-8c9e-09efb25b33d6" />

4. To delete a Part, we select it in the hierarchy and press the **"Delete Part"** button. We get a pop-up menu to confirm this.

    <img width="329" height="314" alt="Delete selected part from hierarchy" src="https://github.com/user-attachments/assets/edc3bf11-d2ce-4a6f-9bfb-099ecc6de96e" />
    <img width="325" height="312" alt="Delete pop up" src="https://github.com/user-attachments/assets/d793bb4a-d382-41d2-b767-a1e7dacb5c04" />
    <img width="329" height="313" alt="Deleted result" src="https://github.com/user-attachments/assets/74d3f4f6-4fc1-4495-a363-a7744736d6f1" />

    We can also change the Part name with double click. **But we must mantain the original Part name somewhere in the final name.**
    <img width="328" height="314" alt="Double click to change Part name" src="https://github.com/user-attachments/assets/c7a43dc3-ebdd-4637-8d85-f188b08e4bd2" />

5. Once all our desired Parts are added we create the guides with the **"Create Guides"** button. This guives us a group of locators for each Part we have. _For now the limbs start with the Shoulder / Hip and the las guide works to help the orientation of the Wrist / Ankle._
You will also see an extra guide outside the main guide hierarchy that works as the pole vector position for the IK system.
    
    <img width="1170" height="509" alt="Comparition Guides Iron Giant Correct" src="https://github.com/user-attachments/assets/204c9aed-bc03-4a0b-b17f-5197907c90a0" />

6. Whe the guides are ready you can click de "Create Rig" button. Everything that is created will go under a main group and you will get two Main controls for the rig. You can the adjust the size of the controls according to the geometry.

    <img width="578" height="511" alt="Controls Iron Giant Lims" src="https://github.com/user-attachments/assets/ac37acd9-b714-4a28-8b1d-c10f3e9f257b" />

