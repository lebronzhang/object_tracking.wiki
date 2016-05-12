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
* $ ./librealsense_tracking \<device_id\> -D 