TagSLAM is a ROS-based package for simultaneous multi-camera localization and mapping (SLAM) using the popular AprilTags. TagSLAM could be viewed and downloaded via the following link.

[Git: Tagslam](https://berndpfrommer.github.io/tagslam_web/)

### Workflow Overview
After obtaining a rosbag containing image frames, the Sync_and_detect node is first used to detect AprilTags in all the images within the rosbag. The detected tag images and tag information are saved into another rosbag.

![Sync_and_Detect Result](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/sync_tag_result.png)

In the detection phase, different detection methods can be configured, with the commonly used ones being "MIT" and "Umich." The Umich algorithm excels in detecting tags at small angles, but after expanding the tag count to 30 and performing tests, the MIT method demonstrated better performance in this project.

After loading the rosbag containing the detection results, the Tagslam node is used to perform SLAM calculations, and the results can be observed using the Rviz visualization window. Additionally, by subscribing to the body_rig path rostopic output, the camera's path can be saved to a TXT file for further use.

![Rviz 3D view](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/rviz_result.png)

### Configuration and Key parameters
The detection process involves fine-tuning and parameter adjustments. Key configuration files include:

1. Cameras.yaml
This file stores the camera calibration results, including:
Intrinsics: Camera intrinsic parameters [fx, fy, cx, cy].
Distortion model:"radtan" or "plumb_bob" for the standard radial/tangential model. Parameters correspond to OpenCV values: k1, k2, p1, p2, k3.

2. Tagslam.yaml
This file contains the tag position information. To convert relative pose information into absolute pose information, the Tagslam algorithm requires:

* The size of all tags.
* The pose information of at least one tag, typically the first tag detected during the process.

Additional key parameters include:

* minimum view angle: This variable excludes tags with very small relative angles to the camera.
* max_num_incremental_opt: Controls the number of incremental optimizations allowed before performing a full graph optimization.

For different optimizations mentioned above:
 
* Incremental Optimization: Efficiently adjusts only the affected parts of the graph when new data is added, without re-optimizing the entire graph.
* Full Optimization: Performs a comprehensive global optimization of the entire graph to ensure consistency and accuracy.

Adjusting max_num_incremental_opt balances precision and performance. Lower values trigger full optimizations more frequently, suitable for high-accuracy scenarios. Higher values reduce the frequency of full optimizations, better suited for real-time scenarios.

Due to lighting conditions and the absence of stabilization, the quality of the captured video was limited. In some cases, certain max_num_incremental_opt values resulted in the camera's position failing to converge. After multiple trials with values ranging from 10 to 65, successful results were obtained with max_num_incremental_opt set to 55. Converting the path file into readable csv file for Metashape, tagslam result could be used in Metashape software for 3d-reconstruction.

The gif below shows how the camera path looks like in Matlab plot3.
![matlab camerapath](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/camera_trajectory.gif)


The green rectangular block in the middle represents the re-modeled pipe frame, while the surrounding area shows the trajectory of the camera. The camera's path has been specially designed.

### Tags on Pipe Frame and Camera Path
In the tagslam algorithm, the following two factors significantly affect the setup of Apriltags:

1. When tagslam estimates the camera's position, if only one tag is visible, the localization quality will be very poor. If the tag is far from the camera, the estimated position of the camera will be highly unstable. 

2. When the tagslam algorithm encounters a new tag, it estimates the pose of the new tag based on the positions of other known tags in the same frame. In this case, if no known tags are present in the frame when the new tag is detected by the Apriltag algorithm, the new tag will not be assigned a pose, leading to detection failure. To address this, more tags need to be placed on the structure. Even without measuring their poses, these additional tags can still be beneficial.

Finally, more than 30 tags were placed on the structure. By approximating the structure as a rectangular prism, more than six tags were placed on each of its front, back, left, and right sides. Additionally, eight tags were placed in the hollow top-down view structure.

The camera shooting strategy for this structure was also optimized. We abandoned the idea of controlling the camera to move in a circular path around the structure because this old method often led to two unfavorable situations during turns:

* "Apriltag Swap Warning": This often occurred when the relative angle between the Apriltag and the camera was around 45 degrees. The algorithm would consider the Apriltag at risk of flipping, causing it to fail to fit properly. 
* Due to detection issues, old tags and new tags might not appear in the same frame, preventing the new tags from obtaining a pose.

Finally, the updated approach treated the structure's top as face A, and the front, back, left, and right sides as faces B, C, D, and E, respectively. The camera followed an A-B-A-C-A-D-A-E shooting sequence. After getting position and pose of all the tags, camera would be controlled to move in a circular path around the structure to complete the photo dataset from each perspective. During repeated observations, we noticed that tags on face A were detected best due to lighting conditions. Therefore, we used tags on face A as a reference as much as possible. To further improve detection, we reduced the camera's movement speed when transitioning from face A to other faces, ensuring smoother movement.
