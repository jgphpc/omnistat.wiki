#!/bin/bash

srun -N1 -pmi300 -t10 --pty bash
uenv start -v default  prgenv-gnu/7.1.0:2395424936

gpuarch=gfx942 # mi300
hipver=$(hipcc --version |grep ^HIP |cut -d" " -f3)
build=build+$gpuarch+$hipver

# rocm/7 ok but without gpudirect: (release ko!)
CC=mpicc CXX=mpicxx cmake \
-DCMAKE_HIP_ARCHITECTURES=$gpuarch \
-DCSTONE_WITH_GPU_AWARE_MPI=OFF \
-DCMAKE_BUILD_TYPE=Debug \
-DSPH_EXA_WITH_CUDA=OFF \
-DBUILD_TESTING=OFF \
-DBUILD_ANALYTICAL=OFF \
-S sphexa.git -B $build

cmake --build $build -t sphexa-hip -j

# wget --quiet https://jfrog.svc.cscs.ch/artifactory/cscs-reframe-tests/sphexa/50c.h5

# MPICH_GPU_SUPPORT_ENABLED=0 
OMP_NUM_THREADS=16 srun -u \
--uenv=prgenv-gnu/7.1.0:2395424936 --view=default -N2 -n8 -c16 -pmi300 \
./mi300-vars-nogpudr.sh \
build*/main/src/sphexa/sphexa-hip \
--init evrard --glass ./50c.h5 -n 100 -s 2 # OK

- rocm-smi --showenergycounter

# SEDOV
-N1 -n4 -c32 -pmi300 -n  400 -s 2 / 5.01456s / 64000000  global particles
-N1 -n4 -c32 -pmi300 -n  800 -s 2 / 23.3069s / 512000000 global particles
-N1 -n4 -c32 -pmi300 -n 1000 -s 2 / 44.504s / 1000000000 global particles = 1e9
-N1 -n4 -c32 -pmi300 -n 1600 -s 2 / OOM

-N1   -n4  -c32 -pmi300 -n 1000 -s 2 / 44.504s / 1000000000 global particles = 1e9 np/cn
-N2   -n8  -c32 -pmi300 -n 1250 -s 2 /  / 
-N4  -n16  -c32 -pmi300 -n 1500 -s 2 /  / 
-N8  -n32  -c32 -pmi300 -n 2000 -s 2 / 55.604s / 
#-N32 -n128 -c32 -pmi300 -n 3100 -s 2 /  /
-N32 -n128 -c32 -pmi300 -n 2000 -s 2 / 21.9476s /
-N64 -n256 -c32 -pmi300 -n 2000 -s 2 / 13.1055s /

-N96 -n384 -c32 -pmi300 -n 2000 -s 2 / 12.0132s / with omnistat: munmap_chunk(): invalid pointer
-N96 -n384 -c32 -pmi300 -n 1000 -s 2 /  / 
