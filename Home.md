Learning to Manipulate Objects from Experience
=

----
> Navigation

>- [Summary](#summary)
>- [Quickstart](#quickstart)
>- [Structure](#structure)
>- [Video](#video)
>- [FAQ](#faq)


Summary
-
----


Quickstart
-
----
####**step 1:  get start**
Before you start this program, you should install the Ein (see the following link for installation: http://h2r.github.io/ein/install/).

Then use GUN screen to run the project. Go to the root of your catkin workspace and run:
>$ BAXTER=your_baxter screen -c src/ein/ein_baxter.screenrc

“your_baxter” is the ID number of your baxter.

if you don't have the screen, you should install it:
>$ sudo apt-get install screen

This command will start a screen session preloaded with useful windows. Our program for the right arm is primed in window 0. typing ``1` switches to window 1.

If at any time you need to quit, you can type``:quit` in the screen session.

Next we should calibrate the camera(see the following link for calibration: http://h2r.github.io/ein/calibration/ ).

####**step2: picking objects**
Now you need to create a background map.
>goHome
tableUpdateBg

then make a model for your object	
>tableQuickScan
tableLock3dGrasp
clearClass3dGrasps

you can incrememtally move the arm to the gripping position. for example:
>zDown 
zDown 
...
xUp
yUp
zDown

save it 
>add3dGrasp
writeFocusedClass

Now you can note the output folder(catkin_ws/src/ein/default/). You can rename that folder but don't move it. Once renamed to, say, “bottle”, you can reload the object with 
> endArgs”bottle”setClassLabels


Structure
-
----
####**step1:**
- installation
- get start
- calibration

####**step2:**
- create background map
- make a model
- picking objects

Video
-
----
FAQ
-
----
