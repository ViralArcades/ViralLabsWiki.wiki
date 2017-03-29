This page will describe the purpose of and how each non-static Asset works in the environment.

* [NVR Player](#nvr-player)
* [Sci-Fi Hand 2](#sci-fi-hand-model)
* [Hand Position](#hand-position)
* [Panels](#panels)
* [SteamGameInter](#steamgameinter)
* [Timer](timer)
* [FinalPosition](#finalposition)
* [Projectors](#projectors)
* [Holographic Button](#holographic-button)
* [WorkingCategoryDisk](#workingcategorydisk)

# NVR Player  
The Controller for the player in the environment.  
From the NewtonVR asset and has a camera and the feature to interact with objects and the feature to replace the controller model with custom models.

### Head  
This object acts as the eyes of the player.
Has a camera component and the **Steam VR_Fade** script which is steams class for dealing with fading the camera, and the [Fade](Fade) script which deals with the initial wake up sequence of the player. 

### NVR Hand  
This is a script attached to the left hand and right hand objects and deals with interactivity what buttons are used to hold and use objects.  
The Hold Button will be the button used to interact with objects such as picking up objects or in our environment rotate the disks. While interacting with the object, the objects rigidbody will appear in the Rigidbody slot in the component.  
The NVR Hand script has been edited to add the [Steam VR_Tracked Controller]() script on play, in order to track what buttons on the controller has been pressed.

### Using Custom Models  
To use custom models must have  
2 prefab of the model for each hand, 1 will act as the collider and 1 will be the trigger.  
The collider prefab will be placed in the Hand Physical Collider slot and needs a Collider with **Convex** and a rigidbody.  
The trigger prefab simply needs a Collider with **Is Trigger** and is placed in the Hand slot.  

# Sci-fi Hand Model  
The prefab model to replace the custom model and also will have hold the laser and setup logic.
The prefab has the [Hand Setup](Hand Setup) script made to ensure the model works as anticipated.   
The prefab has a crystal GameObject within it which is placed where the triangular source of light is on the palm.  
The Crystal GameObject is oriented so that the down direction is pointing directly out of the palm. The Crystal GameObject also has a line renderer component which is used by the [Laser](Laser) script (also attached to the Crystal) to draw the laser when an important object is hit.

# Hand Position  
An Object used to place the hand models correctly in the environment.  
On play of the scene , the transform of the hand models are set to some arbitrary values, placing them in a undesirable place. To avoid that, the desirable transform values of the hand model are stored in the Hand Position GameObject. So that as soon as the scene starts, the gloves transform values are taken from the Hand Position transform.

# Panels  
This Prefab holds all the panel screen assets and the animation and logic pertaining to each panels in the environment.  
The main Panel is a canvas to hold all the screens. It holds the [SerialUISummoner](SerialUISummoner) script which deals with the order which the screens appear and disappear.  

### GlowingKey  
Each of the GlowingKey asset has a canvas group component and an animator and represents a section of the panel.  
The canvas group is used due to the alpha control which helps make it seem like the screens are fading and blinking in and out.  
The animator holds the animation clip of making the screens appear and disappear and is used by the [SerialUISummoner](SerialUISummoner) script.  

**GlowingKey (1)** holds the **thumbnail** asset which has an image component to show the thumbnail and the [Panel Display]() Script which holds all the thumbnails and trailers for each game.  

**GlowingKey (2)** holds the **RawImage** asset which has a Raw Image component to display the trailer on, an Audio Source for sound from the trailer and the [Play Video]() Script which handles playing the trailer and setting the audio source accordingly.  

**GlowingKey (3)** holds a panel with text within it. The text shows the difficulty rating for the game.  

**GlowingKey (4)** holds a panel with description text within it. The description is set by the [Panel Display]() Script.  

# SteamGameInter  
Made for the sole purpose of holding the [Game Interact]() script. This is for the process of going into and out of the game.  

# Timer  
A canvas Holds the **TimerText** asset wwhich is a text and holds the [Timer]() Script which deals with the count down timer of the game.

# FinalPosition  
An object used to symbolize the final location of the player after the starting sequence. The transform values are used by the [Fade]() Script to move the player.  

# Projectors  
There is a Projector Prefab for every category disk in the environment.  
Each projector has a [Follow Spinner]() Script which makes the projector move with the disks.  
Each projector also holds a spotlight with a **Light Shafts** Script which lets the spotlights become volumetric and look as if it is projecting the disks.  

# Holographic Button  
This Objects acts as the button to start the game.  
Has the [StartGame](StartGame) Script and a collider for the laser from the hand models to hit.  

# WorkingCategoryDisk  
The main Prefab for the interactable disk.  
Holds the [Set Height](Set-Height) Script which sets the heights dynamically, and the **Activate** Script which simply plays the disk start up animation.  
Each disk represents a category of games and holds 4 games on each disk.

### How Disks Works  
Based off the **letter spinner** asset from the NewtonVR asset package.  
For each disk, there is a Rigidbody and Collider needed for it to be interactable. A hinge joint component where the connected Body is a Rigidbody located in the center of the disk and the hinge joint is set so that the disk can only rotate in the z axis. The object which holds the rigidbody for the connected body is the parent object of the disk. There is a [Spinner](Spinner) Script attached which handles the logic to determine which quadrant is currently selected.  
The model of the disks are held as child objects in the disk called **Disks**.  
Sibling to each disk GameObject, is two GameObjects. **ArrowRight**, which points to the current quadrant and a **TextResult** which shows what the currently selected quadrant is, from **A** to **D**.  
To test if the **ArrowRight** is placed accurately, enable the mesh renderer of the **TextResult** and play the scene and rotate the disk to see when the letter changes.

### How Disks Revolve around player  
Similar to how the disks work, There is a large invisible disk "**CategorySpinner**" which the player is placed in the center of. Each of the 4 disks is placed in one quadrant of the **CategorySpinner**. Like the game disks, the **CategorySpinner** has a hinge joint component with the connected body on a Rigidbody located in the center. There is a Rigidbody and a collider component, but the Collider for the **CategorySpinner** is placed below ground since it never needs to come in contact with the player and also the Colliders of the game disks would interfere.  
The **CategorySpinner** also holds a similar spinner script without the need to set a parent rigidbody when gripped.  
The **CategorySpinner** also has a animator component attached which holds the animations of the disks.
