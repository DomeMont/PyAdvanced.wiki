# Preview

https://github.com/user-attachments/assets/ebefda27-0563-4f40-bdd5-9057dcbafa54

https://github.com/user-attachments/assets/a87c987c-df84-45cd-be08-54d4e9353bf8

https://github.com/user-attachments/assets/0a5d2f92-b141-42e6-8903-19a969bab90d

<img width="332" height="492" alt="PickAPart_ViewTreeUI" src="https://github.com/user-attachments/assets/8ca0b2c8-8e33-41d5-9baf-eb29309b4f22" />

# How to use

For now you can open the PickAPart.py module in maya and execute it. Upon launching the tool, we are presented with this window:

<img width="340" height="494" alt="Screenshots Documentation-21" src="https://github.com/user-attachments/assets/9225920a-7ae7-476b-bdb8-ae3793ba2b4a" />

1. We start by writing the name of the group that will contain our rig.

<img width="340" height="102" alt="Screenshots Documentation-02" src="https://github.com/user-attachments/assets/06e20161-c750-458d-92ef-a073eaa6ba77" />

2. In the left drop down menu we can choose the Part that will be added.

<img width="340" height="469" alt="Screenshots Documentation-03" src="https://github.com/user-attachments/assets/1b1456e0-09af-4bb5-9ce5-bbbec48e05c6" />

3. With the **"Add Part"** button we add the selected Part to the hierarchy down below.

<img width="340" height="469" alt="Screenshots Documentation-04" src="https://github.com/user-attachments/assets/be5cc035-c639-44b3-8ab7-11e56590bfcb" />
<img width="340" height="469" alt="Screenshots Documentation-05" src="https://github.com/user-attachments/assets/524ecba3-bfbb-4255-8334-47b8c1eb3194" />

If a Part is selected in the view tree the added Part will go under it in the hierarchy

<img width="340" height="469" alt="Screenshots Documentation-06" src="https://github.com/user-attachments/assets/39041e2c-7390-4bbd-8f4c-35752259e64d" />
<img width="340" height="469" alt="Screenshots Documentation-07" src="https://github.com/user-attachments/assets/7cee292d-47ea-4ca5-ab99-68019c60d4a5" />

4. We can also change the hierarchy by selecting a Part, then selecting the Part we want to be the parent an using the **""Parent Part""** button

<img width="340" height="469" alt="Screenshots Documentation-08" src="https://github.com/user-attachments/assets/6d1ed423-8e49-4dcc-8e94-310241d6ad57" />
<img width="340" height="469" alt="Screenshots Documentation-09" src="https://github.com/user-attachments/assets/082f5826-15da-49a2-a06d-28ece2a787a3" />

5. To delete a Part, we select it in the hierarchy and press the **"Delete Part"** button. We get a pop-up menu to confirm this.

<img width="340" height="469" alt="Screenshots Documentation-13" src="https://github.com/user-attachments/assets/1fb55b15-a864-4eb2-bc62-7dc12afec64e" />
<img width="340" height="469" alt="Screenshots Documentation-14" src="https://github.com/user-attachments/assets/a4ecee64-4930-4b08-a2b2-53b5dddc0667" />
<img width="340" height="469" alt="Screenshots Documentation-15" src="https://github.com/user-attachments/assets/c45d1f43-386f-425e-b67a-3311a382c992" />

It also works if a Part has items under it

<img width="340" height="469" alt="Screenshots Documentation-10" src="https://github.com/user-attachments/assets/593e8b03-1ecc-4d4b-aeb2-e21897d6f7e3" />
<img width="340" height="469" alt="Screenshots Documentation-11" src="https://github.com/user-attachments/assets/e131f1a5-2d40-48c5-b692-e34f376d0428" />
<img width="340" height="469" alt="Screenshots Documentation-12" src="https://github.com/user-attachments/assets/b4b25ea7-e542-494c-a295-9148e4536787" />


6. We can also change the Part name with a double click. **But we must maintain the original Part name somewhere in the final name.**

<img width="340" height="469" alt="Screenshots Documentation-16" src="https://github.com/user-attachments/assets/b4e949f4-9afe-4c8a-af0f-41675b2c74a8" />

7. Once all our desired Parts are added we create the guides with the **"Create Guides"** button. This gives us a group of locators for each Part we have. _The last guide works to help the orientation of the chain and will not get any kind of controller or system._
_You will also see an extra guide outside the main guide hierarchy that works as the pole vector position for the IK system in the case of the limbs._
    
<img width="340" height="469" alt="Screenshots Documentation-17" src="https://github.com/user-attachments/assets/cc88375a-b67c-4e88-b144-ad9f4c10003d" />
<img width="409" height="469" alt="Screenshots Documentation-19" src="https://github.com/user-attachments/assets/ddfa6160-f750-4fc2-a7c6-0fbc97490dc2" />

7. When the guides are ready we decide the size of the controls. And click the "Create Rig" button. Everything that is created will go under a main group and you will get two Main controls for the rig. You can then adjust the size of the controls according to the geometry.

<img width="340" height="469" alt="Screenshots Documentation-18" src="https://github.com/user-attachments/assets/f5bef98e-493a-41c4-a787-688d96358562" />   
<img width="409" height="469" alt="Screenshots Documentation-20" src="https://github.com/user-attachments/assets/4af02d81-6ccf-4788-9d7e-5a450107bc42" />

