# CSCS Alps beverin, rocm/7.1, MI300

## Documentation

- [How to ssh to CSCS](https://docs.cscs.ch/access/mfa/#multi-factor-authentication)
- [What is uenv ?](https://docs.cscs.ch/build-install/uenv/)

## Login to beverin

- ssh -x <user>@beverin.cscs.ch

```shell
sinfo -s
PARTITION AVAIL  TIMELIMIT   NODES(A/I/O/T)
mi300        up 1-00:00:00      0/125/3/128
mi200        up 1-00:00:00        0/12/1/13
```

## Run

- Get files:
    - [scripts/rocm710_mi300.slm](https://raw.githubusercontent.com/wiki/jgphpc/omnistat/usermode/scripts/rocm710_mi300.slm)
    - [scripts/omnistat.cscs](https://raw.githubusercontent.com/wiki/jgphpc/omnistat/usermode/scripts/omnistat.cscs)

```
grep True omnistat.cscs

grep ssh_key omnistat.cscs

sbatch rocm710.slm
```

### Configure ssh

- ~/.ssh/cscs-key must be valid (i.e recent, see https://docs.cscs.ch/access/mfa/)
- vim ~/.ssh/config 

```
Host nid002536
  HostName nid002536
  User piccinal                              # <----- your username here
  IdentityFile /users/piccinal/.ssh/cscs-key # <----- your username here
  IdentitiesOnly yes
```

- test ssh to compute node is working with:

```shell
ssh nid002344 amd-smi static |grep -m1 gfx
# TARGET_GRAPHICS_VERSION: gfx942
```

## Build

### Clone omnistat.git

```shell
git clone --depth=1 https://github.com/ROCm/omnistat omnistat.git
ln -s omnistat.git omnistat # !!!
```

### Install VictoriaMetrics prod

```shell
wget https://github.com/VictoriaMetrics/VictoriaMetrics/releases/download/v1.138.0/victoria-metrics-linux-amd64-v1.138.0.tar.gz
tar xf victoria-metrics-linux-amd64-v1.138.0.tar.gz
rm victoria-metrics-linux-amd64-v1.138.0.tar.gz
./victoria-metrics-prod --version
```

### use MI300 node to build

```shell
srun -N1 -pmi300 -t10 --pty bash
# Next commands will be executed on a MI300 node

```

#### setup uenv

```shell
uenv --version  # 9.1.2
uenv image pull build::prgenv-gnu/7.1.0:2395424936
uenv start -v default  prgenv-gnu/7.1.0:2395424936
ls -l /user-environment/  # that's the mount point that user will normally use
```

#### setup python env

```shell
cd omnistat
/user-environment/env/default/bin/python -m venv venv
#ln -s venv/bin/activate activate
source venv/bin/activate
```

#### Build Omnistat with performance counter collector

```shell
cd omnistat # .git
cat pyproject.toml

BUILD_ROCPROFILER_SDK_EXTENSION=1 ./venv/bin/python -m pip install .[query]
# Successfully built omnistat
# -> ./venv/lib/python3.12/site-packages/omnistat/rocprofiler_sdk_extension.cpython-312-x86_64-linux-gnu.so

cd ..  # !
which python
# /capstor/store/cscs/cscs/public/omnistat/mi300/prgenv-gnu/7.1.0/omnistat.git/venv/bin/python
python -c "import omnistat"
python -c "import omnistat.rocprofiler_sdk_extension"
deactivate
```

#### Build kernel tracing collector

```shell
libdw_ROOT="/user-environment/linux-zen3/elfutils-0.193-dr2m4x34wz3phcepdqc76ohorxxtrgas" \
cmake -S omnistat/rocprofiler-sdk/ \
-B build+kerneltracing+rocm710 \
-DBUILD_KERNEL_TRACE_LIB=ON \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_CXX_COMPILER=g++

cmake --build build+kerneltracing+rocm710 -j
# -> ./build+kerneltracing+rocm710/libomnistat_trace.so
```

#### Code changes

##### omnistat/venv/lib/python3.12/site-packages/omnistat/omni_util.py +340

```python
    myuenv = 'uenv run --view=default prgenv-gnu/7.1.0:2395424936 --'
    cmd = f"nice -n 20 {myuenv} {sys.executable} -m ..."
```    

##### omnistat/omni_util.py

- if more time is needed to detect collectors:

```python
for iter in range(1, 35):
```
