# Extracting the timetables
Ok, so now we know how the main directory structure works. Now we can try downloading the induvidual swf files and exrtacting frames from them.

Surprisingly finding a way to do this was harder than I thought. Most of the software was windows-only, didn't have any command line support or just crashed on startup. For a while I attempted to write a python script that would take screenshots of each frame, but then I found the [JPEXS Free Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler) project, which solved all my troubles.

JPESX can be run straight from the command line, and can extract the induvidual frames into .png files by running:

`ffdec -export frame <location> <swf file>`

The way we monitor the changes in the timetables is by creating a md5 hash of the downloaded .swf file and then comparing the hashes every time. If they don't match we hash the file and export the frames.

The scripts get executed every set amount of hours using the linux built in chrontab, thus automatically pulling updating the local timetables.