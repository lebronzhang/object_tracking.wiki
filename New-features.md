### Recognition

* Now, you could start tracking target model with recognition first! And you could always switch to recognition mode at any time， just press 't' or 'T'. Please remember that only if you add "--model \<model_filename.pcd\>", you could get into recognition mode, otherwise you are in segmentation mode. For example,

   **$ ./librealsense_tracking 048140127701 -P --model apple.pcd**


   if you are not familiar with the usage of librealsense_tracking, you could use "-h" for help.

* Explanation
   1. **Recognition mode**: When you launch the program, the program will start with recognizing the target object in the scene first, then it will start tracking the object. Only when you press 't' or 'T', the program would recognize the target object again.
   1. **Segmentation mode**: When you launch the program, the program will start with segmenting the objects in the scene first, and choose the one which is the closest to the camera as the target model, then it will start tracking the object. Only when you press 't' or 'T', the program would segment the scene and get a new target model again. 

### Save model pcd file during object tracking

   * Now, you could save model pcd file during object tracking, just press 's' or 'S' and you will get a pcd file of the object which you are tracking now, named as "model.pcd" in your working directory.

### Track fixed segmented model

   * You can track the already segmented model now by adding parameter "--model model_filename.pcd" in the command line, for example:

 **$ ./librealsense_tracking 1271000184 --model model.pcd** 

* Note

   These two features functions well, but the program cannot recognize the position of the fixed segmented object at the beginning unless you put the target object in the scene to the tracking area, it will begin to track.