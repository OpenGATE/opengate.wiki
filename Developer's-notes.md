
# Current (priority)
* (now): Volume refactoring
* (todo next): Simulation as a json file


# Next steps:
* visualisation of voxelized volume with 3D slices
* Refactor sources
* Refactor actors
* Consolidate: Simulation user API and rename geometry_manager
* Retrieving repeated volumes of detailed information (position etc), once built. Important for PET design
* Consolidate subprocess system: handle subprocessing in Simulation class (rather than engine)

## Consolidate refactored volumes
* remove unnecessary warning in RepeatParametrisedVolume (issue #279)
* in ImageVolume: dump also sorted LUT if a label image is requested so the user can associate labels and materials. 
* option in ImageVolume to assign origin and rotation in an inout image as translation and rotation to the ImageVolume object 
* Check and improve RepeatParametrisedVolume
