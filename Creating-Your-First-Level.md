Let's start by creating the simplest possible level.

Select **New Project** from the File menu or press **Ctrl+N**. 

### Create the Road Path

We'll start by creating a level that is entirely straight to check everything is working.

![Insert Point](http://www.massdestruction.co.uk/layout/images/insertpoint.png)

Press one of the Insert Point buttons on the right hand side. You've just added your first section of road. You'll see it appear in the 2D and 3D view.

![Straight Section](http://www.massdestruction.co.uk/layout/images/straight.png)

Now let's keep inserting more straight sections by pressing the button a few more times. All levels in OutRun are a fixed length, which is hard coded in the game engine. Therefore, to create a complete level we must keep inserting road sections until we've reached that length.

![Level Length](http://www.massdestruction.co.uk/layout/images/levellength.png)

The **Level Length** indicator shows how close we are to reaching that length. Keep pressing the insert button until we reach 100% and the insert buttons become greyed out. 

### Saving & Export

The crucial thing to understand about LayOut is that it has no undo whatsoever. Whilst I'm not aware of any bugs at launch, it is still likely to be buggy and unstable. Save multiple copies of your work as often as possible!

LayOut saves projects to an XML format. Now would be a good time to press **Ctrl+S** or click the save icon. 

To play the level in CannonBall (and in forthcoming versions on the original arcade hardware) we must export the level. Choose the **File -> Export -> Export & Run** option.

![Export And Run](http://www.massdestruction.co.uk/layout/images/exportandrun.png)

If you've configured CannonBall correctly, CannonBall should start with the rather boring level you've just created. 

![CannonBall Preview](http://www.massdestruction.co.uk/layout/images/cannonball1.png)

At this point, you may wish to edit your CannonBall **config.xml** file so that CannonBall bypasses its frontend menu. Change the setting in **<menu>** to **<enabled>0</enabled>** to disable the menu. 