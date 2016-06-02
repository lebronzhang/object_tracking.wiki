### Save model pcd file during object tracking

   Now, you can save model pcd file during object tracking, just press 's' or 'S' and you will get a pcd file of the object which you are tracking now, named as "model.pcd" in your working directory.

### Track fixed segmented model

   You can track the already segmented model now by adding parameter "--model model_filename.pcd" in the command line, for example:

 $ ./librealsense_tracking 1271000184 --model model.pcd 

if you are not familiar with usage of librealsense_tracking, you could use "-h" for help.

#### Note

These two features functions well, but the program cannot recognize the position of the fixed segmented object at the beginning unless you put the target object in the scene to the tracking area, it will begin to track.