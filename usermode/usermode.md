# Installation

## CSCS Alps beverin: rocm/7.1

- [How to login to CSCS](https://docs.cscs.ch/access/mfa/#multi-factor-authentication)
- ssh -x -J <user>@ela.cscs.ch <user>@beverin.cscs.ch

```shell
sinfo -s
PARTITION AVAIL  TIMELIMIT   NODES(A/I/O/T)
mi300        up 1-00:00:00      0/125/3/128
mi200        up 1-00:00:00        0/12/1/13
```

### UENV

- [What is uenv ?](https://docs.cscs.ch/build-install/uenv/)
- copy the uenv stack locally:

#### setup uenv

```shell
uenv --version  # 9.1.2
uenv image pull build::prgenv-gnu/7.1.0:2395424936
uenv start -v default  prgenv-gnu/7.1.0:2395424936
ls -l /user-environment/  # that's the mount point that user will normally use

cd $SCRATCH
sqfs=$(uenv image inspect --format="{sqfs}" prgenv-gnu/7.1.0:2395424936)
unsquashfs $sqfs
ls squashfs-root/linux-zen3/
# alternatively: cp -a /user-environment/ .
```

> [!NOTE]
> This is a temporary workaround, `uenv run` should be used instead.

#### clone omnistat.git

```shell
git clone --depth=1 https://github.com/ROCm/omnistat omnistat.git
```

#### setup python env

- [scripts/activate_rocm710.sh](https://raw.githubusercontent.com/wiki/jgphpc/omnistat/usermode/scripts/activate_rocm710.sh)

```shell
source activate_rocm710.sh  # file is in the wiki
python3 -m venv --system-site-packages myvenv+rocm71
ln -s myvenv+rocm71/bin/activate activate.rocm71
source activate.rocm71
```

#### install omnistat + required deps

```shell
# pip install -U pip
pip install -r omnistat.git/requirements.txt
pip install -r omnistat.git/requirements-query.txt
```

- test with:

```shell
./omnistat.git/omnistat-monitor
    curl localhost:8001/metrics |grep rocm # OK
```

### Install VictoriaMetrics

```
wget https://github.com/VictoriaMetrics/VictoriaMetrics/releases/download/v1.138.0/victoria-metrics-linux-amd64-v1.138.0.tar.gz
tar xf victoria-metrics-linux-amd64-v1.138.0.tar.gz
ls vmetrics/victoria-metrics-prod
```

### Code changes

#### omnistat.git/omnistat/collector_rocmsmi.py

```python
smi_lib = '/capstor/scratch/cscs/piccinal/beverin/sph/omni/uenv/prgenv-gnu/7.1.0/linux-zen3/rocm-smi-lib-7.1.0-udwoualaysvnoejgsd5gr3yyssrdbuuj/lib/librocm_smi64.so.1.0'
```

#### omnistat/collector_rocprofiler.py

```python
cscs = '/capstor/scratch/cscs/piccinal/beverin/sph/omni/uenv/prgenv-gnu/7.1.0/linux-zen3'
hip_lib = f'{cscs}/hip-7.1.0-g47cucfs6y5jfahtprmzjusgnub4owoa/lib/libamdhip64.so'
rocprofiler_lib = f'{cscs}/rocprofiler-dev-7.1.0-i7wbbbgrx7jjp4o2xroyj5j263dkzplv/lib/librocprofiler64v2.so'
```


#### omnistat/omni_util.py

- more time is needed to detect collectors:

```python
for iter in range(1, 35):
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
ssh nid002536 date
```

### Configure omnistat config file


- [scripts/omnistat.cscs](https://raw.githubusercontent.com/wiki/jgphpc/omnistat/usermode/scripts/omnistat.cscs)


```shell
cp omnistat.cscs .  # file is in the wiki
```

- Enabled collectors: `grep True omnistat.cscs` and `grep ssh_key omnistat.cscs`

```shell
enable_rms = True
enable_rocm_smi = True
enable_rocprofiler = True
enable_network = True
enable_vendor_counters = True

ssh_key = ~/.ssh/cscs-key
```
# Run

## CSCS Alps beverin: rocm/7.1

- [scripts/rocm710.slm](https://raw.githubusercontent.com/wiki/jgphpc/omnistat/usermode/scripts/rocm710.slm)

```
sbatch rocm710.slm
```
