The code is a mess, its really hard to get started! Lets fix this :+1: 

# Important tasks (with lead)
* Delete unused / broken jupyter notebooks. (Lead Håvard)
* * Move notes etc. into a subdirectory called "prototyping" so that only documented and easily understandable notebooks are in the root level
* Delete C++-code (Lead Martin)
* * Delete all of the C++-code. We will not use it. If we need it, it will still be in the history / tag related to the paper. 
* Remove wind stress (Lead André)
* * The wind stress implementation is a mess - lets stick with NetCDF / numpy arrays as input, and use linear interpolation in space and time. 
* * This requires implementing interpolation, etc.
* Backport experiences from SWSimulators here. (Lead André)
* * Ie., cudacontext, ipythonmagic, etc. 
* Implement / check bathymetry (Lead Håvard)
* Address the CI-issue (Lead Martin)


Notes and ideas below:
* Delete unused / broken jupyter notebooks. These have no value anymore. I (André) suggest that notebooks which are in progress and used during prototyping are placed in a separate folder called "prototyping". That makes it easier to maintain the most important notebooks. 
* Separate codebase into C++/CL-code (archive) and the Python/CUDA (continued development). Python/CUDA will continue to live in the 'gpu_ocean' repository.
* Add jupyter notebook with a set of few (small) examples of how to set up the simulator + write at least some documentation
* Add possibility to use real-world data (i.e. bathymetry, land mask, wind forcing etc.) from netcdf files.
* Read drifter observations from file (use Ann Kristin's code).
* Fix (Travis) CI, or at least make a plan.
* Testing CUDA, how to make it happen. (Local CI slave/instance?)
* Kjøre med ekte data fra NETCDF (batymetri)
* Kjøre med wind frocing fra Netcdf
* This list is probably too long, so we should start the hackathon with prioritizing and culling tasks.
* test/integration with opendrift