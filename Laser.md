Script attached to the crystal object attached to each glove.  
This script deals with the render of the laser, instantiates the hit marker and the [raycast](https://docs.unity3d.com/ScriptReference/Physics.Raycast.html) and all the objects it could hit.

The lasthit gameobject is to get the gameobject that was last hit by the raycast  
The lasttran vector is to get the transform of the last gameobject hit by the raycast  
The growntran is to emphasize certain interactable objects making them come out of the screen
The laserLine lineRenderer class is for the laser
The mark gameobject is to grab the hitmarker game object
The actualMark is to instantiate the mark gameobject

## Start Function  
The LayerMask lines and the sortingLayerName is for the lasers to be rendered on top of the UI components of the panel or else the lasers would be underneath.  
The actualMark gameobject and the LaserLine class is then defined to be used later.  

## Update Function
Declares a Raycast and updates the laserline origin to the crystal transform every frame.  
Once the Raycast hits something, the laser line is drawn from the origin to the hitmark, and the mark is shown with this part of the code 

           laserLine.enabled = true;
           if (!markshowing)
           {
               actualMark.SetActive(true);
               markshowing = true;
           }
           actualMark.transform.LookAt(transform);
           actualMark.transform.position = hit.point;
           laserLine.SetPosition(1, hit.point);

The next section deals with whether something that is intractable with the laser is hit. The first if statement code deals with checking whether the gameobject hit was the previous object hit and if it was not, then if the last object was outlined, make sure that it is not emphasized (because this means that the laser was on an intractable item and is now not or not the same one). Then set the lasthit object to the currently hit object and define the growntran.

           if (hit.collider.gameObject != lasthit)
           {
               if (lasthit != null)
               {
                   lasthit.transform.localPosition = lasttran;
                   if (lasthit.GetComponent<Outline>())
                   {
                       lasthit.GetComponent<Outline>().enabled = false;
                       outlined = false;
                   }
               }
               lasthit = hit.collider.gameObject;
               lasttran = lasthit.transform.localPosition;
               growntran = new Vector3(lasthit.transform.localPosition.x, lasthit.transform.localPosition.y, lasthit.transform.localPosition.z - 15f);
           }

Next part of the code checks if the object hit is to be emphasized and if it is, then emphasize it.  
The part after checks what type of oject was hit, if it was the play button or a thumbnail or a overlay and then sets the corresponding boolean to true if it was hit or else false. (all other objects hit do not matter).  
The part after deals with what happens if nothing was hit by the raycast initialized.  
The mark and laser is disabled, and if lasthit existed, set it back to where it was before.
