# Extracting the timetables
Ok, so now we know how the main directory structure works. Now we can try downloading the induvidual swf files and exrtacting frames from them.

Surprisingly finding a way to do this was harder than I thought. Most of the software was windows-only, didn't have any command line support or just crashed on startup. For a while I attempted to write a python script that would take screenshots of each frame, but then I found the [JPEXS Free Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler) project, which solved all my troubles.

JPESX can be run straight from the command line, and can extract the induvidual frames into .png files by running:

`ffdec -export frame <location> <swf file>`

The way we monitor the changes in the timetables is by creating a md5 hash of the downloaded .swf file and then comparing the hashes every time. If they don't match we hash the file and export the frames.

The scripts get executed every set amount of hours using the linux built in chrontab, thus automatically pulling updating the local timetables.

# Extracting the timetable names
So... Heres the thing. AscTimetables seems to remove a timetable when it has no lessons in it (I'm guessing to save server space) But this also means that we have issues when the timetables change, since our nice and hard coded list is missaligned with the frame numbers (timetables). This means that the wrong timetable gets shown compared to the selector.

Now, the simple solution would be to export the list straight from the AscTimetables program, but since this is a unofficial mirror, we don't have that luxury, so our good friend timetables.xml comes into play here.

In the same folder as the main flash applet, there also exists a xml file that feeds information to the applet. 
This xml file has a list off the names, timetable id's and files that are needed for the flash applet to work.
This means that we can access this file directly, and pull all the new timetable names from it. 

The python script in this repo is responsible for all of this. The url parametre is the url to the timetables.xml file, and the teachers veriable is the location of the (specifically made) html file you want it to dump the data to.

Since it's just xml, we get the file, make into a easily readable data type and then just create all the necesarry <option id="blah"></option> tags for all the objects that match the tag we are searching for. 

You can change the tag it searches for in the xml by changing the 'teacher' in `for teacher in root.iter('teacher')`
