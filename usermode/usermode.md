# Installation

## beverin

- [login to CSCS](https://docs.cscs.ch/access/mfa/#multi-factor-authentication)
- ssh -x -J <user>@ela.cscs.ch <user>@beverin.cscs.ch

```bash
sinfo -s
PARTITION AVAIL  TIMELIMIT   NODES(A/I/O/T)
mi300        up 1-00:00:00      0/125/3/128
mi200        up 1-00:00:00        0/12/1/13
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

- more time is needed to detect collector:

```python
for iter in range(1, 35):
```

### rocm/7.1

- [uenv software stack](https://docs.cscs.ch/build-install/uenv/)
- copy the uenv stack locally:

```
uenv --version  # 9.1.2
uenv image pull build::prgenv-gnu/7.1.0:2395424936
uenv start -v default  prgenv-gnu/7.1.0:2395424936
ls -l /user-environment/
cd $SCRATCH
cp -a /user-environment/ .
```

- git clone https://github.com/ROCm/omnistat omnistat.git
