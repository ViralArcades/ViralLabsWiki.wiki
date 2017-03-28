This page will describe the purpose of and how each prefab works in the environment.

* [NVR Player](#nvr-player)
* [Sci-Fi Hand 2]()
* [Hand Position]()
* [Panels]()
* [SteamGameInter]()
* [Timer 1]()
* [FinalPosition]()
* [Projectors]()
* [Holographic Button 2]()
* [WorkingCategoryDisk]()

# NVR Player  
The Controller for the player in the environment.  
From the NewtonVR asset and has a camera and the feature to interact with objects and the feature to replace the controller model with custom models.

### Head  
This object acts as the eyes of the player.
Has a camera component and the **Steam VR_Fade** script which is steams class for dealing with fading the camera, and the **Fade** script which deals with the initial wake up sequence of the player. 

### NVR Hand  
This is a script attached to the left hand and right hand objects and deals with interactivity what buttons are used to hold and use objects.  
The Hold Button will be the button used to interact with objects such as picking up objects or in our environment rotate the disks. While interacting with the object, the objects rigidbody will appear in the Rigidbody slot in the component.  
The NVR Hand script has been edited to add the **Steam VR_Tracked Controller** script on play, in order to track what buttons on the controller has been pressed.

### Using Custom Models  
To use custom models must have  
2 prefab of the model for each hand, 1 will act as the collider and 1 will be the trigger.  
The collider prefab needs a Collider with **Convex** and a rigidbody.  
The trigger prefab simply needs a Collider with **Is Trigger**.  

