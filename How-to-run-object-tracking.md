### 0.Please refer to the link below to setup PCL with librealsense_grabber:
* https://github.com/lebronzhang/pcl/wiki/How-to-build-PCL-with-librealsense_grabber

### 1.Clone the source code from remote repository

* $ git clone https://github.com/lebronzhang/object_tracking.git

### 2.Create build direcrtory
* $ cd object_tracking
* $ mkdir object_tracking-build 
* $ cd object_tracking-build

### 3.Generate Makefile etc.
* $ sudo cmake ..

### 4.Compile and build
* $ sudo make 

### 5.Run the librealsense_tracking
1. Put the object within the range of the camera.
2. $ ./librealsense_tracking \<device_id\> -D 
   
   e.g. $ ./librealsense_tracking 1271000184 -D

### Note
* I have filtered the camera data beyond 1.0m to enhance the fps of the tracking, so you should make sure the object is in the range of the camera (e.g. R200: 0.5m-1.0m)
* If you need a tracking method which uses a fixed and segmented beforehand model, you could refer to this one:

   http://pointclouds.org/documentation/tutorials/tracking.php