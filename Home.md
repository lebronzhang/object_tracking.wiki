### Latest News

* 2016-06-02

   Recognition has been enabled, If you want more details, please take a look at [[New features]]

* 2016-05-23

   Two new features have been enabled, including:

       1. Save model pcd file during the object tracking when user presses the key 's' or 'S'.

       2. Track segmented model by reading the local pcd file.

### Introduction

   * This is a more flexible and useful tracking code which starts tracking without preparing to make segmented model beforehand. I got this code refer to 

   https://github.com/PointCloudLibrary/pcl/blob/master/apps/src/openni_tracking.cpp

*  I changed openni_grabber to the librealsense_grabber and the filter direction of the acquired pointcloud(to adjust for RealSense camera), and it is worked.

*    I used RealSense R200 as the test device and tested in my desktop, which has a processor of Intel® Core™ i7-
5960X CPU @ 3.00GHz × 16. The average fps of tracking is around 20 fps. Figure 1 shows the initial state after the tracking program has been launched and figure 2 shows the tracking state.

*    You can check the link below for the guide of how to run object tracking with RealSense device and PCL:

   [[How to run object tracking]]

### Note
* If you need a tracking method which uses a fixed and segmented beforehand model, you could refer to this one:

   http://pointclouds.org/documentation/tutorials/tracking.php

![Initial state](https://github.com/lebronzhang/object_tracking/blob/master/image/initial%20state.png)
**Fig. 1 Initial state**

![Tracking state](https://github.com/lebronzhang/object_tracking/blob/master/image/tracking%20state.png)
**Fig. 2 Tracking state**