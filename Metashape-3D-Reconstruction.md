## Number of Photos for Reconstruction
During the tagslam processing, the ZED-ros-wrapper sends messages to the rostopic at a rate of 15 frames per second, while the ZED-2i camera itself captures images at 30 frames per second. In the entire video, more than 5,700 photos were available for use in Metashape modeling. However, importing all frames at once not only requires a lot of computational power but also does not result in higher-quality modeling.

After several attempts, we concluded that 400 photos is an optimal number—enough to obtain a sufficient number of frames while maintaining the modeling quality at an acceptable level. The following picture shows the camera path of 400 images.

![camera_path](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/camera_path_metashape.png)

For selecting frames, we used a Python script to match the frame numbers from the tagslam processing results with the photos exported by the ZED-2i. This was made possible by the fact that the tagslam output also includes the exact timestamp of each frame.


## 3D Reconstruction
After importing the images, we removed all photos with a quality score lower than 0.75 as measured by Metashape. Before aligning the photos, we imported the camera poses from the tagslam output.

Upon receiving the camera pose as a reference, Metashape combines this reference with its own aerial triangulation method to output the estimated position and pose, which is then applied during photo alignment.

When combining the reference with the aerial triangulation method, Metashape adjusts the weights given to both by tuning the precision of the reference.

After a series of tests, we found that the best results were achieved when the location precision of the reference was set to 0.1m and the pose precision was set to 5 degrees. The results will be shown below.

The following images shows the overall view of the reconstruction models made by metashape. The left side model didn't import the tagslam reference, the right side set reference accuracy as 0.1 meter and 5 degrees.

<p float="left">
  <img src="https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/overview_notag400.png" width="350"/>
  <img src="https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/overview_op0.1.png" width="350"/>
</p>

The following images shows the downward part performance of the reconstruction models made by metashape. The left side model didn't import the tagslam reference, the right side set reference accuracy as 0.1 meter and 5 degrees.

<p float="left">
  <img src="https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/down_notag.png" width="350"/>
  <img src="https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/down_op0.1.png" width="350"/>
</p>

It can be observed that, in the lower part of the model, the introduction of the reference from tagslam significantly reduced the gaps in the pipe model, showing a remarkable improvement.


## Error Calculation
After processing, Metashape can output the estimated location and pose, which are processed using the aerial triangulation method. We compared these with the initial tagslam input and plotted histograms to display the frequency distribution of the errors.

For location, the position error can be quantified using the Euclidean distance, as follows:

$$
\text{Error} = \sqrt{(X_{\text{est}} - X_{\text{tag}})^2 + (Y_{\text{est}} - Y_{\text{tag}})^2 + (Z_{\text{est}} - Z_{\text{tag}})^2}
$$

Within which, 'est' means estimated location, while 'tag' means location from tagslam. The following figure shows the path comparison between the estimated location from Metashape and the location directly obtained from TagSLAM.

![error_path](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/0202/Error_path.png)

The following figure presents the error frequency distribution between the estimated location and the location directly obtained from TagSLAM.

![errorbar_path](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/0202/path_errorbar.png)

It can be observed that the average error in the estimated camera location is approximately 1.5 meters. Therefore, the data obtained from TagSLAM is not entirely accurate and can only be used as a reference. In contrast, Metashape optimizes the alignment further after receiving reference data.

The data obtained from TagSLAM consists of two parts: location and pose. The camera pose is typically described using Euler angles (yaw, pitch, and roll). The following figure shows the pose comparison between the estimated pose from Metashape and the pose directly obtained from TagSLAM.

![eulerpath](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/0202/Euler_path.png)

The following figure presents the error frequency distribution between the estimated pose and the pose directly obtained from TagSLAM.

![eulererror](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/0202/Euler_errorbar.png)

It can be observed that in terms of Euler angle errors, roll is the most accurate, followed by pitch, while yaw has the lowest accuracy.

## Scale bar and measure.

In the subsequent processing, to further correct the size of the generated model and obtain an absolute depth map, a scale bar needs to be set to guide the model to the absolute scale. First, markers will be added to the original images, and a scale bar will be created between pairs of markers to input the absolute dimensions. In this project, the AprilTag pasted on the pipe frame has a known size of 7 cm, so markers can be directly created around the AprilTag.
![picture_marker](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/picture_point.png)

The markers and AprilTags created in different images will be reflected in the model. In the model, we can further check whether the established markers and scale bars are correct.
![model_scarebar](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/model_scalebar.png)

At the same time, the error of the scale bar can be observed in the options.
![scale_error](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/scalebar_error.png)

After establishing enough scale bars, the error has decreased to an acceptable scale. At this point, the measure tool can be used to measure the AprilTags that do not have markers and scale bars. It can measure the perimeter, which is exactly the correct 28 cm, indicating that the overall absolute scale estimation is very successful.

![measure](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/measure.png)



