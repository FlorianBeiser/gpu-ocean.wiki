## Barents Sea Test Case
We will focus on the Barents sea as the first real-world case. The North-Atlantic is another possible real-world case with many drifters available.

Features/tasks that must be implemented/done:
* Grid parameters (Use Nordic 4 km grid?)
* Wind drag and bathymetry (finish work from previous hackathon)
* Importing drifter data (look to Ann Kristin's code: https://github.com/annks/FinnmarkEXP)
* External boundary conditions (model nesting)
* Find area

Features/tasks that would be nice to have implemented/done:
* Projections
* Land mask
* Fimex – generate high-resolution c-grid from Nordic 4 km

Data sources:
* /lustre/storeA/project/fou/hi/stormsurge_eps/to_martin_and_kai_GPU (forcing, bathymetry and results)

## Other
 * Fix (Travis) CI, or at least make a plan
 * Testing CUDA, how to make it happen. (Local CI slave/instance?)
 * Integration with OpenDrift (1st approach: OpenDrift-readable netCDF-files)