The video input device used here is the stereo camera ZED-2i. 

![ZED_2i Camera](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/calibration_result.png)

During the process of remapping and using Tagslam, only images from a single camera (right camera) of the ZED-2i will temporarily be used for detection and modeling.

When using this stereo camera, it is necessary to first utilize the ZED-SDK, which can be downloaded from the following link:

[Zed_SDK_release](https://www.stereolabs.com/en-au/developers/release/3.8)

The SDK version 3.8 supports Ubuntu 18 installed on the experimental equipment.

This SDK includes basic toolkits such as ZED-Explorer and ZED-Calibration. ZED-Explorer is primarily used for configuring ZED parameters, while ZED-Calibration is used for camera calibration. The calibration results for the left and right cameras are stored separately and will be critically utilized in tagslam.

![Calibration Result](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/calibration_result.png)

Files recorded by ZED-Explorer are stored in the SVO format, which is specific to the ZED camera. These recordings can be repeatedly accessed for review, including captured footage, depth maps, IMU data, and more.

![Zed_explorer](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/zed_explorer.png)

Since the data detected by tagslam is wrapped in rosbag format, the zed-sdk must also publish data to ROS topics, which can then be wrapped into a rosbag. The ROS wrapper officially released by ZED can publish information from SVO files to ROS topics, enabling direct calls within the ROS environment or storage into rosbags.

Additionally, since the experimental platform is based on Ubuntu 18.04 with ROS1 Melodic installed, an earlier version of the ROS-SDK is used. Therefore, the early version of ROS Wrapper 3.8.X is utilized, and it can be accessed via the following link.
[Git: ZED-ros-wrapper releases](https://github.com/stereolabs/zed-ros-wrapper/releases)

The support package required for the ROS Wrapper, ZED-ROS-Interface, can be accessed via the following link.
[Git: Zed-ros-interfaces](https://github.com/stereolabs/zed-ros-interfaces)
