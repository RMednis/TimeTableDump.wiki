# Reverse Engineering the AscTimetables flash applet

Before starting this project it was necessary to understand how the flash applet was made.

The chrome dev tools helped a lot in this case, by allowing me to check what files were loaded, aswell as looking at the page source code I was able to determine the following:
* The main **index.html** just contains an embedded swfcombiner flash file and text to display if the browser doesn't support flash.
* All the teacher names/room numbers/class numbers are stored in a file called **timetable.xml** in the same directory. 
* The main file that gets loaded when opening the page is **swfcombiner.swf**
* The student timetables are stored in **index.swf** in the same directory.
* The teacher timetables are stored in **teachers.swf** in the same directory.
* **There seems to be a hard limit of 50 tables per swf file**.
   * If there are more than 50 timetables then the creation software splits the timetables into multiple swf files.
   * When split the swf files will have _(number) text appended to their name (for example index_0.swf, index_1.swf)
   * After splitting all timetables will have the same amount of frames that there are timetables, but anything after 50 will be blank.  