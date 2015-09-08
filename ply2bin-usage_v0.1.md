## Usage

The general usage of ply2bin is 

    ./ply2bin [Options]

where the options are

     [-p|--pointCloud]  pose cloud in ply format  (mandatory)
     [-f|--poseFile]    pose file (mandatory)
     [-m|--macAddress]  camera mac adress (mandatory)
     [-d|--mountPoint]  mount point  (mandatory)
     [-o|--output]      output directory
     [-a|--align]       alignment transformation
     [-s|--scale]       scale factor file to have metric scale
     [-t|--addTrans]    additional transformation 
     [-j|--useJson]     export point cloud in json file or binary file. Default is binary
     [-i|--pano]        complete path of the eqr panorama associated to pose file
     [-x|--sx]          x-coordinate shift to get true aligned coordinates
     [-y|--sy]          y-coordinate shift to get true aligned coordinates
     [-z|--sz]          z-coordinate shift to get true aligned coordinates

We assume that the ASCII pose file (one file per panorama) get the following format

      R_00  R_01  R_02
      R_10  R_11  R_12
      R_20  R_21  R_22
      C_0   C_1   C_2

and that the conversion into rig referential is given by X_rig = R ( X_pc -C ), where X_rig is a 3D point in rig coordinate frame, and X_pc the corresponding point in point cloud coordinate frame. R is the rotation matrix defined by the first three lines of the pose file and C is the 3D point given by the fourth line of the pose file.

We assume that all the rigid transformation that are applied to the point cloud are given in an ASCII file with the same file format as the pose file.

Concerning the scale factor file, it is assumed to be an ASCII file of one line with the following structure

     scale_x   scale_y  scale_z 

where scale_x, scale_y, scale_z are the scale factors in the directions x, y, z respectively.

## parameters description

     Parameter        Type     Description 

    --pointCloud      string   Complete path of the point cloud in ply format you want to export.
    --poseFile        string   Complete path of the pose file.
    --macAddress      string   MAC address of the considered camera
    --mountPoint      string   mount point the calibration folder (/data/ where camera folder's path is /data/camera)
    --outputDirectory string   Folder where you want to store your .bin .json files. If the folder does not exists, it will be created.
     --align          string   (optionnal) Complete path of the alignment transformation applied to point cloud.
     --scale          string   (optionnal) Complete path of the scale factor file used to have metric scale.
     --addTrans       string   (optionnal) Complete path of the rigid transformation applied to the point cloud before the transformation that align the point cloud. 
     --useJson         0/1     (optionnal) boolean indicating if we export point cloud in json or binary file format. Default (=0) is binary file format
     --pano           string   (optionnal) Complete path of the eqr panorama associated to pose file (used only to print the projected point cloud in the full EQR panorama)
     --sx             double   (optionnal) shift to add the x coordinate of aligned point cloud in order to get the correct value of aligned coordinate 
     --sy             double   (optionnal) shift to add the y coordinate of aligned point cloud in order to get the correct value of aligned coordinate 
     --sz             double   (optionnal) shift to add the z coordinate of aligned point cloud in order to get the correct value of aligned coordinate 