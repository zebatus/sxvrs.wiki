# **SXVRS** - Simply eXtendable Video Recording System

Several years ago, I came to idea to create simple, lightweight python script which will be able to record ip camera streams into local files with ability to write in a loop. During this years I added a lot of usefull options letting me to detect motion and objects, sending alerts to my email. I also made simple web interface script, just to control how it's going.

_Main idea - keep it simple: keep it simple to configure script, keep it simple to modify script_

For my use case, I need a system, that will continiously lookup for all of my IP Cameras located arround of my house, record data, take snapshots, and alert me if someone enters into my private area. Of course, this script is highly configurable and you may find it usefull in other situations, just take a try and start configuring your own system. Configuration file is really reach, and in this wiki, I will try to paste some of my usefull configuration tricks.

Later I found it really usefull to interact with my HomeAssistant server. For example It is possible to automatically dissable recording or detection when I'm returning home, and automatically start lookup when I'm away. And at this point, I realized the full power of neural networks (..say hello to skynet). I'm only in the beggining of my jorney, and will try to implement as much as possible, to make my home not only see the pictures, but also understand what it see.

For the current release, this application will let you:
*  record your IP camera streams into local file
*  configure encoding with a power of ffmpeg command line
*  maintain storage for recorded files, automatically clean it
*  take snapshots, store them in the way whatever you need
*  compare snapshots and detect motion 
*  detect objects inside taken snapshot.
*  remember detected objects
*  take an actions on each detected object with remembering if needed.
*  control all processes by using web interface

![Preview of the detection feature](https://drive.google.com/file/d/1NlwDKhZ4arfTd3VfHma0Y7nmXcAgi5YP/view?usp=sharing)
