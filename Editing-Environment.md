# Starting Off
Create a folder in the D drive called Environment and have the project folder called EnvironmentProject but the actual project name will be Environment project

# Assets
This section will describe the purpose of and how each non-static Asset works in the environment.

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
The NVR Hand script has been edited to add the **Steam VR Tracked Controller** script on play, in order to track what buttons on the controller has been pressed.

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
Each immediate child object holds a canvas group component to control the alpha of the child objects, and a animator component which holds the animation to fade and blink in and out.  

### Canvas Object  
Holds the translucent background image.

### titlepanel Object  
Holds the text for the title which changes as the disks are spun.

### Thumbnails Objects  
Holds the thumbnail image for that spot for each game. Has the [thumbnail](thumbnail) script which handles which image is displayed for each game and also deals with setting the image as the large overlaying image. Also has a outline to show when it is selected. The Thumbnail object also holds the [PanelDisplay](PanelDisplay) script which deals with interpreting the letter given by the disk to be what category and game. also sets the trailer and the game path.

### video Object  
Holds a image object which has a [PlayVideo](PlayVideo) script that deals with when to play the trailer and sets the movie texture to the material. The movie texture is set by the [PanelDisplay](PanelDisplay) script.

### playbutton Object  
has a playbutton object which has a [StartGame](StartGame) script and collider which when the laser hovers over tells the laser script that it is on the play button. And also sends the signal to the **SteamGameInter** object to start the game.

### descriptionpanel Object  
holds a description object which has a text component specific for each game.

### ratinglabel Object  
holds a image object for the border image of the rating label and a text object for the "APPROVAL" text.

### difficulty Object  
Much like the rating label but for difficulty.

### ratingpanel Object  
holds a image object for the border image for the rating and a text object for the specific rating for each game.

### difficultypanel Object  
holds a image object for the border image for the difficulty and another image object for the specific difficulty for each game.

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
