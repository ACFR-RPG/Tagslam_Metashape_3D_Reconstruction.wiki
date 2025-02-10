After completing the 3D reconstruction in Metashape, we exported the model as an OBJ file and imported it into Blender for further processing to construct the dataset.

In the dataset, the required raw images can be viewed in Metashape, while the necessary depth maps are generated in Blender.

In Blender, the camera pose must be correctly set to obtain the corresponding depth maps. In Metashape, camera poses are stored in the format (x, y, z, yaw, pitch, roll). By setting the camera in Blender using the ZYX rotation order, we can achieve depth results that closely match the original images.
The following figures are origin pictures, models in blender and depth map in blender.

![origin](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/0209/origin.png)

![model](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/0209/model.png)

![depth map](https://github.com/ACFR-RPG/Tagslam_Metashape_3D_Reconstruction/blob/main/Wikipic/0209/depthmap.png)