## 16-March-2015
Committed **rev 5** where I removed the NLA space editor. This editor is also tied closedly to the action (dopesheet) editor so I had to comment some code there as well. This will be undone after I take the action editor offline.

## 13-March-2015

My first commit is blender-2.73a, which is 226Mb in pure sources! I downloaded the sources from the blender.org page. Next will be fixing compilation on mingw32 and then I will start to remove space-types and other components one by one. After I have removed quite a bit I will clean up the sources for unneeded ones. I'm very curious to find to what extent I can reduce the size of the sources after I'm done. I bet it's under 10Mb.

Blender is a pretty decent application. It's basics were designed over 20 years ago and still it performs like no other open source app I know. The design is so robust that I expect it to last for at least another 20 years...

The first commit (**rev 2**) took me more than 1 hour to commit! We finally I have the original blender sources in trunk.

**rev 3** this commit was a simple fix for mingw32 compilation. I have added a few defines for some missing functions and added a lib folder with static and dynamic libraries and header files.

Blender has a number of space editors, which are pieces of code that take care of the user interaction . See [[Blender space editors]]. I will remove now one editor (logic), so I can make a diff and reverse engineer how an editor is coded in blender. On the page called [[Space Logic]] you will find the diff and I will try to document the function of each part of the code.