# Flatiron's Popeye and Rusty clusters

## Installation

Following the system staff's recommendations, we suggest installing Dedalus in a Python virtual environment using the system-installed Python, MPI, and HDF5:

```
# Load modules
module load openmpi/5.0.6
module load fftw/mpi-3.3.10
module load hdf5/mpi-1.14.5
module load python-mpi/3.12.9

# Make virtual environment (change path/name as you like)
export VENVDIR=~/software/venvs
python3 -m venv --system-site-packages $VENVDIR/d3_312

# Unload python as it messes up some paths
module unload python-mpi

# Activate virtual environment and upgrade some stuff
source $VENVDIR/d3_312/bin/activate
pip3 install --upgrade pip cython setuptools wheel mpi4py numpy scipy

# Build and install Dedalus from local source
CC=mpicc python3 setup.py build_ext --inplace --force
pip3 install --no-build-isolation --editable .
```

## Startup

Make a quick bash script which you can source from the command line or a slurm script to set everything up:

```
# Load modules (note: no python here)
module load openmpi/5.0.6
module load fftw/mpi-3.3.10
module load hdf5/mpi-1.14.5

# Activate virtual environment
export VENVDIR=~/software/venvs
source $VENVDIR/d3_312/bin/activate

# Recommended settings
export OMP_NUM_THREADS=1
export HDF5_USE_FILE_LOCKING='FALSE'
```

## GPU support

### NVIDIA

Include CUDA modules for installation/startup:

```
module load cuda/12.8.0
module load cudnn/9.2.0.82-12
```

Install CuPy from pip in the virtual environment (note this can be done before or after building Dedalus):

```
pip install cupy-cuda12x
```

### AMD

Include ROCM modules for installation/startup:

```
export MODULEPATH=/mnt/home/gkrawezik/modules/rocky9:$MODULEPATH
module load rocm/10.2.0
```

Install CuPy from pip in the virtual environment (note this can be done before or after building Dedalus):

```
export CUPY_INSTALL_USE_HIP=1
export ROCM_HOME=/mnt/home/gkrawezik/local/rocky9/rocm/10.2.0
export HCC_AMDGPU_TARGET=gfx942
pip install cupy
```
