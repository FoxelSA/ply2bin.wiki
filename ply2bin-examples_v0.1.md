## Examples 

We present here some usage examples of the software ply2bin.

### minimal example

The following line

    ./ply2bin  
          -p  ../global/FinalColorized.ply  
          -f  ./1428101428_123456.txt  
          -d  /data/ 
          -m  AA-BB-CC-DD-EE-FF
          -o ./binary-files/

will create 1428101428_123456.bin in the folder ./binary-files/, which is ready to use in the DAV interface.

### export using an additional transformation.

When the point cloud is merged with an other using a rigid transformation, we need to invert this transformation before projecting the point cloud on the panorama. The following line

    ./ply2bin  
          -p  ../global/FinalColorized.ply  
          -f  ./1428101428_123456.txt  
          -d  /data/ 
          -m  AA-BB-CC-DD-EE-FF
          -o ./binary-files/
          -t  ../additional-transform.txt

will create 1428101428_123456.bin in the folder ./binary-files/, which is ready to use in the DAV interface. Using the parameter -t, during the projection step, we undo the transformation used to merge the point cloud so that the point cloud we project is in the referential frame that is used at the end of the reconstruction process.

### export projection of full EQR image

The following line

    ./ply2bin  
          -p  ../global/FinalColorized.ply  
          -f  ./1428101428_123456.txt  
          -d  /data/ 
          -m  AA-BB-CC-DD-EE-FF
          -o ./binary-files/
          -i  ../../result_1428101428_123456.tif

will create 1428101428_123456.bin in the folder ./binary-files/, which is ready to use in the DAV interface. The full eqr image with the projected point on it is in the output folder and is named result_1428101428_123456-projected-pc.tif


### export an aligned point cloud in binary format

The following line

    ./ply2bin  
          -p  ../global/FinalColorized.ply  
          -f  ./1428101428_123456.txt  
          -d  /data/ 
          -m  AA-BB-CC-DD-EE-FF
          -o ./binary-files/
          -a  ../aligned-transformation.txt
          -s  ../aligned-scale.txt
          -x  12345.6789
          -y  12345.6789
          -z  12345.6789

will project a metric and aligned point into the eyesis pose 1428101428_123456. We assume here that the alignment transformation is given by the linear transformation defined by the pose file aligned_transformation.txt and aligned-scale.txt. During the export, we add the shift x,y,z to each aligned aligned 3D point in order to recover the true MN95 coordinates.

Remark : The alignment transformation is given by the following relation X_a =  R ( scale * X_pc - C ), where X_a is an aligned 3D point and X_pc the corresponding point in the point cloud coordinate frame.

### export in json file format

The following line

    ./ply2bin  
          -p  ../global/FinalColorized.ply  
          -f  ./1428101428_123456.txt  
          -d  /data/ 
          -m  AA-BB-CC-DD-EE-FF
          -o  ./json-export/
          -j  1

will create 1428101428_123456.json in the folder ./json-export/. Note that eache json file contains the following informations : for each point, the depth, point index, azimuth, elevation, height and aligned coordinate of each 3D point of the point cloud. Here is an example of what the json file looks like, 
       
     {
     "nb_points": 6163373,
     "points_format":  ["depth", "index", "theta", "phi", "x", "y", "z"],
     "points":  [
      3.407731,0,6.978497,1.115949,2501645.208700,1117445.722900,393.444000,
      2.873729,1,6.510988,1.229873,2501646.000500,1117446.075600,393.431000,
      9.843239,2,2.602740,0.349299,2501640.199100,1117454.234800,393.116000,
      8.192055,3,2.609384,0.400285,2501641.325700,1117452.945800,393.166000,
      8.234135,4,2.583425,0.411081,2501641.150400,1117452.816700,393.159000,
      8.274085,5,2.581455,0.417325,2501641.107300,1117452.807200,393.109000,
      ...

