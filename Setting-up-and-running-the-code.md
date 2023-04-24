# Setup

## Python virtual environments
It is generally a good idea to work in a python virtual environment. The virtual environment provides a completely separate python environment to you in which you can easily install all the packages you need and are at the same time separated from other packages installed on your machine. This way, it is easy to exactly define the environment and prevent misconfiguration.

Instructions for how to setup a virtual environment are all over the internet, one example is [here](https://hepdata-lib.readthedocs.io/en/latest/setup.html#sec-setup-virtualenv).

## Setup on LXPlus / LPC
If you want to run at either LXPlus or the LPC infrastructure, use these instructions to create and activate a working environment:

```bash
# Source the underlying Python3 env
source /cvmfs/sft.cern.ch/lcg/views/LCG_95apython3/x86_64-centos7-gcc8-opt/setup.sh

# Create Python3 virtual env for this project
ENVNAME="jmecoffteaenv"
python -m venv ${ENVNAME}

# Activate & add libraries to PYTHONPATH
source ${ENVNAME}/bin/activate
export PYTHONPATH=${PWD}/${ENVNAME}/lib/python3.6/site-packages:$PYTHONPATH
```

You can leave the environment by typing `deactivate`. You can later reactivate it by sourcing the `activate` script shown above.

It is useful to save this script into a `env.sh` to conveniently set up the environment every time:
```bash
source /cvmfs/sft.cern.ch/lcg/views/LCG_95apython3/x86_64-centos7-gcc8-opt/setup.sh
ENVNAME="jmecoffteaenv"
source ${ENVNAME}/bin/activate
export PYTHONPATH=${ENVNAME}/lib/python3.6/site-packages:$PYTHONPATH
```

### Package installation

This package can be cloned locally, built and installed via pip. The instructions are as follows:

```bash
git clone git@github.com:cms-jet/jme-cofftea.git

# Build the project
cd jme-cofftea/
python setup.py sdist bdist_wheel

# Install via pip (in editable mode)
# Make sure to execute this from the root directory of the project (i.e. /path/to/jme-cofftea)
pip install -e .
```
