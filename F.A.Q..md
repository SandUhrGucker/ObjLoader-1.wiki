Q: I got an Error "arguments to dbus_message_new_method_call() were incorrect" or "D-Bus not built"
A: Try to compile as root fixed that for me.

Q: I got an Error "ERROR: Can't open: i5.obj"
A: The Obj is hardcoded in this repo. Your object-file must be named i5.obj!

Q: I got an Error "ERROR: Can't open material file"
A: The Material-File is named in the object-file. Just edit the File and correct the name.

Q: I got "undefined Symbol" Messages
A: These are mostly signs of missing Libraries. Read "System requirements" in the Wiki

Q: I Got Memory/Segfaults
A: Pay attention on a corect Blender-Export of your Object- & Material-File!
If You're still in trouble, take a look at your syslog (/var/log/syslog), and use strace (apt-get install strace). Then you will get an Idea what the programm is missing.