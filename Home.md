# Welcome to the OpenHaspDesigner userManual!

We wil use the HaspDesktop Windows application that you may download.

[Download HaspDesktop Windows installer](https://haspdesigner.qrisonline.nl/haspdesktop/haspdesktop_0.3.1_x64-setup.exe)

When you start the HaspDesktop application you wil start with no configuration. So thats where we start. 

# Settings

You need to configure the folowing items;
* Connections
* UI settings
* Plates
* Image store

<img width="200" alt="image" src="https://github.com/user-attachments/assets/c8d25253-78d3-4418-b208-e2bcfbf2ef0e" />

## Connections

Haspdesigner can use the folowing connections that need to be configured;
* MQTT server for communicating with your selected plate
* Homeassistant server for fetching your entities toe use with object events

<img width="200" alt="image" src="https://github.com/user-attachments/assets/f690be43-7330-4c0a-9646-37647a9fb6a3" />

## UI settings

<img width="200" alt="image" src="https://github.com/user-attachments/assets/56949bd2-fbec-4344-894f-f9992d877a9b" />

some settings need explenations others don'l (like grid)

In OpenHasp all objects that are drawn on page0 are also drawn on all other pages. The page0 checkbox determines if the objects drawn on page0 are shown on the other pages.

When the objectId's checkbox is checked you see the objectid's in the objects on your canvas.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/370cebc3-21f7-4983-b0a0-cb21e33adf40" />

The object details checkbox lets you have a popup when clicking (selecting) an object in your design. The popup contains the objectdetails. When you drag or change properties on the object the changed property is drawn in yellow in the object details popup.

<img width="400"  alt="image" src="https://github.com/user-attachments/assets/68bced23-091a-447a-8540-afc628222e2b" />

When Docicons are checked you see the image in the popup when you hover over your components innventory;

<img width="300" alt="image" src="https://github.com/user-attachments/assets/08baef4e-cdae-446c-9901-591931e25d60" />

## Plates

It is not mandatory to setup you plates befor starting with your design. But it might be handy.

<img width="200" alt="image" src="https://github.com/user-attachments/assets/1ca45692-28e3-4e5a-9f00-aee113d9c57a" />

Realy simple: 

<img width="200"  alt="image" src="https://github.com/user-attachments/assets/c49308d3-a53b-4c89-8737-af48da1b8998" />

and then edit your plate

<img width="200" alt="image" src="https://github.com/user-attachments/assets/7b53c282-5f5f-488b-9e58-5ce6c90ac529" />

The edit plate popup window is shown

<img width="300"  alt="image" src="https://github.com/user-attachments/assets/56ba0fa5-5cae-4142-a0a9-7fe3da5e43f3" />

When you done your settings and the plates ip, username and password are correct and you click edit again the dsigner connects to your plate and fetches its details. The tabs are currently under construction but you get an idea what this is for. The goal is to configure the plate from here.
The ftp user is already working this is used to manages files using the ftp protocol on your plate. From the ftp window you can transfer your images that are used in your design to the plate.

<img width="600"  alt="image" src="https://github.com/user-attachments/assets/6138fb52-5b22-4f42-b99b-03c7b36ea25d" />











