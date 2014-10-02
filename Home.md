## Overview - gnoproj

This software is made to perform gnomonic projections from equirectangular panorama tiles to original sensor image, with various methods.

## Dependencies

The libgnomonic comes with the following dependencies : 

* __libgnomonic 0.2 (v0.2)__ <[libgnomonic repository](https://github.com/FoxelSA/libgnomonic)> (provided as sub-module)

*  __libelphelphg__ <[libelphelphg repository]>(https://github.com/FoxelSA/elphelphg) (provided as sub-module)

## Compilation

To clone the repository, use the command : 

    git clone https://github.com/FoxelSA/gnoproj.git --recursive
    cd gnoproj

To build the binaries using cmake, use the command : 

    mkdir build; cd build; cmake ../src && make all
