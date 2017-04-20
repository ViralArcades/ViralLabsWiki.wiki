# Quick Project Overview
The Qt project file is located in "**C:\openvr-master\samples\helloworldoverlay**"  
Must have Qt creator to edit the overlay  
The files worked on are overlaywidget.h and overlaywidget.cpp (for adding functionality) and overlaywidget.ui for the ui of the overlay widget.

*[Setting Up](#setting-up)
* [Working With UI Component](#ui-component)
* [Code Documentation](#code-documentation)
* [Build & Test the Dashboard overlay](#build--test-the-dashboard-overlay)

# Setting Up

# UI Component  
This is mainly done in the overlaywidget.ui file. When you double click the file in the Qt creator IDE, it will open it in the design tab of the IDE.  
The UI is mainly made up of vertical layouts which is used to line things up vertically or horizontally.  
Each vertical layout has a text label which displays text and is edited in the bottom right window.  
The top right window shows the hierarchy and the name for each component of the ui and can the ui components can be called in the code to make changes.

# Code Documentation  
When creating a function, declare that function in the overlaywidget.h in the private slots and then edit it in overlaywidget.cpp  

### OverlayWidget  
Runs and sets up the overlay,
```c++
QTimer *timer = new QTimer(this);
connect(timer , SIGNAL(timeout()),this, SLOT(showTime()));
timer->start(1000);
```  
This Code is used to call the showTime function every second (1000 millisecond)

### showTime  
Uses the QTime class (must include on top)  
declared a QTime variable called "time" which is initialized to 1 hour, by the global constants stated on top of the file
```c++
#define Hour 1;
#define Min 0;
#define Sec 0;
```  
**NOTE:** To change how long the player plays, just change those constants and [rebuild](#build--test-the-dashboard-overlay) the project  
to count down the **addSecs(-1)** function is called and then the global constants are then set to the values in time and the function repeats every second.  
The zero variable is used so that when the time gets to 0 it will stop counting down  
to set the text label in the UI use:
```c++
ui->label_3->setText(time_text);
```

### processes  
This checks for what game is currently being played, runs every second as well and so is called in **showTime()**.  
Every game process name is declared as a string variable at the beginning of the function.  
This function first gets all the current running processes.  
Then, runs a for loop and for each process, it checks if the process name matches any of the game process names by calling the **matchProcessName** function for every possibility of game (so for four games, there are 4 if statements, one for every game process name).  
if there is a match, the game name is saved into the CurGame variable and the int games is incremented.  
The function then checks the value of games and if it is 0, CurGame is set to "None" otherwise, games is set back to 0 and
the CurGame is set to a text label with
```c++
ui->label_2->setText("Currently Playing : "+CurGame);
```

### matchProcessName  
The function takes in a processID and a processName.  
The function gets the process name and checks if it matches processName and then returns a boolean

# Build & Test the Dashboard overlay  

### To Build
Once done with the changes, save the Qt project and 
Go to **"C:\DashboardOverlay\samples\build\helloworldoverlay"**  
Open the helloworldoverlay VCXPROJ File  
**Make sure that in the helloworldoverlay project settings, in the C/C++. Language settings, Disable Language Extensions is set to No**  
Build the project, AND YOUR DONE.

### To Test
Execute the helloworldoverlay executable in  
**C:\DashboardOverlay\samples\bin\win64**  
put on the headset and simply launch the dashboard overlay  
**NOTE** the executable must be running for the overlay to stay