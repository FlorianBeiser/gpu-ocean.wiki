This document describes the architecture of the "GPU-EPS Hav" code base. All changes to this document must be discussed with all involved parties.

## Main Layout
![alt text](https://github.com/setmar/gpu-eps-hav/raw/master/doc/architecture.jpg "Code architecture")

## VC policy
Using two branches, "main" and "development", with the option of adding feature branches as we see fit.

The main-branch shall always compile and run, and merging to this branch should be discussed with at least one other project team member.

The development-branch shall always compile. This is where the main development contributions are committed on a regular basis.

## Dependencies
The project involves several languages and third party libraries/APIs.

Languages:
* C++
* OpenCL C
* OpenGL Shading Language (for visualization)

Libraries/APIs:
* Boost
* NetCDF (file format of choice) / Fimex
* OpenCL
* OpenGL (for visualization)
* FreeGLUT (OpenGL window manager of choice)