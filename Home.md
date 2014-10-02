## Overview - gnoproj

This software is made to perform gnomonic projections from equirectangular panorama tiles to original sensor image, with various methods.

## Presentation

The following pages give access to the presentation of the main algorithms implemented in the library.

Presentation : projections

* [Equirectangular to rectilinear](Equirectangular to rectilinear)
* [Rectilinear to equirectangular](rectilinear to equirectangular)
* [Equirectangular tile to rectilinear](Equirectangular tile to rectilinear)

Presentation : transformations

* [Equirectangular rotation](Equirectangular rotation)

## Development

The libgnomonic current release is 0.1 (v0.1). The master branch contains the beta 0.2 version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The libgnomonic comes with the following dependencies : 

* __libgnomonic 0.2 (v0.2)__ <[libgnomonic repository](https://github.com/FoxelSA/libgnomonic)> (provided as sub-module)

*  __libelphelphg__ <[libelphelphg repository]>(https://github.com/FoxelSA/elphelphg) (provided as sub-module)

## Compilation

To clone the repository, use the command : 

    git clone git@github.com:FoxelSA/libgnomonic.git --recursive
    cd libgnomonic
    git checkout v0.1

To build the binaries using make, use the command : 

    make clean && make all

To generate the documentation, use the command : 

    make documentation

When documentation is generated, the previous one is preliminary removed.
