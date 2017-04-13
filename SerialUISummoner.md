This Script is to control the speed and the animation of the sections of the panel. 
The script has a bool to control when to start the animation and to turn the panel on and off
The script has a float "delay" to control the speed of the animation
The script also has a array of animators called "Children" for the child objects with animators

The Children Animator array is filled with all the animator components of the child objects.
In the update function it simply checks if showing is true and if it is, it will call the activate coroutine which sets each the bool "shown" in each animator to be true in the order of the array. If it is false it will run the deactivate coroutine which which sets the "shown" bool to false in each animator in the order of the array.