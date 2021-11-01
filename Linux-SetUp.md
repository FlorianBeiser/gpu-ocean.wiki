# Setting up gpu-ocean under Ubuntu 20.04 LTS 

## Install gcc compiler 

(Updated 11/2021) The latest version of CUDA (11.5) is not yet compatable with the latest version of the ggc compiler (11.x), wherefore it is necessary to install an older version of the gcc compilers. 
It seems that version 8 is a good compromise.

```
sudo apt-get install gcc-8 g++-8
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-8 80 --slave /usr/bin/g++ g++ /usr/bin/g++-8
```

The successful installation can be checked by
```
gcc --version
g++ --version
```

## Install the NVIDIA 

Follow steps 1 and 2 of [NVIDIA Toolbox Installation Guide](https://docs.nvidia.com/cuda/cuda-installation-guide-linux).
In step 2.7, the `deb` version avoid additional steps, and it is easy to follow directly the installation steps on the download page. 
Do not forget to perform set 12.1, where it is recommended to add those commands also to `.bashrc`


