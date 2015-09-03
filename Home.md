## Overview - ply2bin

This software convert a point cloud in Stanford Mesh Format (*.ply) into a JSON / binary file readable by DAV.

## Dependencies

The ply2bin software comes with the following dependencies : 

* __libgnomonic 0.4.1__ <[libgnomonic repository](https://github.com/FoxelSA/libgnomonic)> (provided as sub-module)

*  __libfastcal 1.3__ <[libfastcal repository](https://github.com/FoxelSA/libfastcal.git)> (provided as sub-module)

* __Doxgen__ for the documentation
* __OpenCV__ v3.0.0 for image input / output 


## Compilation

To clone the repository, use the command : 

    git clone https://github.com/FoxelSA/ply2bin.git --recursive
    cd ply2bin

Then, to build the binaries using cmake, use the command : 

    mkdir build; cd build; cmake .. && make all

To build the documentation, in the build folder, type

    make doc

And the doc will be generated in a doc/ folder, at the root of the repository (i.e. at the same level that src/ and master CMakeLists.txt)
