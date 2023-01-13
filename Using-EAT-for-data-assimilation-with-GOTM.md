**WARNING: this page describes a pre-release (alpha) version of EAT. Functionality, names of executables and APIs, and the arguments they take can all still change before the final public release.**

# Installing

We recommend installing EAT with [Anaconda](https://www.anaconda.com/products/individual). On many systems Anaconda is already installed: try running `conda --version`. If that fails, you may need to load an anaconda module first: try `module load anaconda` or `module load anaconda3`. If that still does not give you a working `conda` command, you can install [Miniconda](https://docs.conda.io/en/latest/miniconda.html).

The first time you use Anaconda, you will need to initialize the conda environment: `conda init bash`. This needs to be done just once, as it modifies your `.bashrc` that is sourced every time you login. After initializing the conda environment, restart your shell by logging out and back in.

There are three ways to install EAT:
* install the prebuilt EAT package:   
  `conda create -n eat -c bolding-bruggeman -c conda-forge eatpy`   
  This creates a new conda environment named `eat` and installs EAT into it. This is the recommended way to install, unless you want to customize the build process or need to use system-provided compilers or MPI libraries.
* build EAT yourself and then install it, using _conda-provided_ packages (compilers, MPI, NetCDF, BLAS, LAPACK). This allows you to customize the build process, which for instance makes it possible to include custom biogeochemical models when building the 1D water column model (GOTM-FABM).
* build EAT yourself and then install it, using _system-provided_ packages (compilers, MPI, NetCDF, BLAS, LAPACK). This is the best option if you will run EAT on a system that requires the use of a preinstalled MPI library, which is typical for HPC clusters. You can still customize the build process as in the previous option.

## Building and installing manually

To obtain the EAT code, build it, and then install it:

```
git clone --recursive https://github.com/BoldingBruggeman/eat.git
cd eat
conda env create -f environment.yml
conda activate eat
bash ./install
```

This above compiles EAT with GOTM and FABM in their default configuration.
You can customize this by editing [`install`](https://github.com/BoldingBruggeman/eat/blob/main/install).
For instance, you can:
* include external codebases with additional biogeochemical models in FABM by changing the line with `cmake ${REPO_DIR}` to something like: `cmake ${REPO_DIR} -DFABM_INSTITUTES="<NAME1>;<NAME2>;..." -DFABM_<NAME1>_BASE=<DIR1> -DFABM_<NAME2>_BASE=<DIR2> ...`
* force the use of specific Fortran compiler by adding `-DCMAKE_Fortran_COMPILER=<EXE>` to the line with `cmake ${REPO_DIR}`

### Staying up to date

To update this repository *including its submodules (PDAF, GOTM)*, make sure you are in the `eat` directory and execute:

```
git pull
git submodule update --init --recursive
conda env update -f environment.yml
conda activate eat
bash ./install
```

## Requirements

If you do not want to use conda at all, you will need to install all dependencies manually:

* [CMake](https://cmake.org) 3.0 or higher
* a Fortran compiler, for instance [gfortran](https://gcc.gnu.org/wiki/GFortran) or [Intel Fortran](https://www.intel.com/content/www/us/en/developer/tools/oneapi/fortran-compiler.html)
* MPI ([OpenMPI](https://www.open-mpi.org), [MPICH](https://www.mpich.org), [Intel MPI](https://www.intel.com/content/www/us/en/developer/tools/oneapi/mpi-library.html), [Microsoft MPI](https://docs.microsoft.com/en-us/message-passing-interface/microsoft-mpi) all work)
* LAPACK and BLAS, which come for instance with the [Intel Math Kernel Library](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl.html)
* [Python](https://www.python.org) 3.8 or higher with [NumPy](https://numpy.org), [mpi4py](https://mpi4py.readthedocs.io), [netCDF4](https://unidata.github.io/netcdf4-python/)

# Data assimilation with a 1D water column model

Here we use the one-dimensional model GOTM-FABM, which describes physical and biogeochemical processes in marine and freshwater water columns.

To begin, you need a working GOTM setup and observations that you would like to assimilate. These observations can be:
* profiles of depth-explicit variables (e.g., temperature, salinity, chlorophyll)
* depth-explicit model variables observed at a particular depth level (e.g., sea surface temperature or chlorophyll)
* depth-independent model variables (e.g., air-sea fluxes, benthic variables)

You can combine any number of these observations.

To add EAT-based data assimilation to a GOTM setup, you create a new Python file in the setup directory. Below we will assume this file is named `run.py`. As a starting point, this file could contain:

```Python
import eatpy
experiment = eatpy.models.GOTM()
filter = eatpy.PDAF(eatpy.pdaf.FilterType.ESTKF, subtype=0)
experiment.add_observations("temp[-1]", "cci_sst.dat")
experiment.run(filter)
```

This does the following:
* `import eatpy` provides access to all EAT routines
* `experiment = eatpy.models.GOTM()` tells EAT that the ensemble members (models) will be instances of GOTM
* `filter = eatpy.PDAF(eatpy.pdaf.FilterType.ESTKF, subtype=0)` creates and configures the data assimilation filter, here the [Error Subspace Transform Kalman filter (ESTKF)](https://doi.org/10.1175/MWR-D-11-00102.1)
* `experiment.add_observations("temp[-1]", "cci_sst.dat")` adds observations on sea surface temperature (GOTM's `temp` variable at the last depth level, `-1`) These will be assimilated. Here they are in a file named `cci_sst.dat`, which must use one of [the predefined observation file formats](#observations).
* `experiment.run(filter)` starts the data assimilation experiment

To run the data assimilation experiment, we will need to start this script simultaneously with an ensemble of GOTM-FABM models:
* First activate the EAT Python environment: `conda activate eat`.
* EAT is MPI-based. To start the runs script together with an ensemble of GOTM models:  
  `mpiexec -n 1 python run.py : -n 10 eat-gotm --separate_restart_file`  
  This creates an ensemble of 10 members (that's the `-n 10`). `--separate_restart_file` specifies that ensemble members differ in their initial state (the _restart file_), which we will have to generate first; this is discussed in the next section. Ensemble members can also differ in their configuration (e.g. particular physical or biogeochemical parameters); this is specified by adding `--separate_gotm_yaml`.

If you run on an HPC cluster, you typically will want to put these commands in a job submission script, so that the simulations run on the compute nodes rather than on the login nodes. An example of a [SLURM](https://slurm.schedmd.com) script that does this:

```
#!/bin/bash
#SBATCH --account=tra21_seamless
#SBATCH --partition=g100_usr_prod
#SBATCH --ntasks 11
#SBATCH --time=01:00:00
#SBATCH --output=%j.out
#SBATCH --error=%j.err

conda activate eat
export PYTHONUNBUFFERED=TRUE
mpiexec -n 1 python run.py : -n 10 eat-gotm --separate_restart_file
```

Note that the allocated number of task (`#SBATCH --ntasks 11`) must match the number of processes started by `mpiexec` (eleven in total: 1 for the run script, 10 for `eat-gotm`).

# Setting up an initial ensemble

Ensemble members can differ in their initial state, which is set via GOTM's restart file (`restart.nc` in a stand-alone simulation), or in their configuration (`gotm.yaml` in a stand-alone simulation). The model is told which of these two options (or both!) is to be used with a namelist file:

```
&nml_eat_model
   !default verbosity is info
   !verbosity=2048 ! silent=64, fatal=128, error=256, warn=512, info=1024, debug=2048
   !all model members are verbose
   !all_verbose=.true. ! default is .false.
   shared_gotm_yaml=.true.
   shared_restart_file=.true.
/
```

This file must be inside your GOTM setup directory and be named `eat_gotm.nml`.

In the above, `shared_gotm_yaml` specifies whether all ensemble members share the same configuration (`gotm.yaml`), whereas `shared_restart_file` specifies whether all ensemble members share the same initial state. If you set `shared_gotm_yaml` to `.false.`, GOTM will looks for one configuration file per ensemble member; these need to be named `gotm_<NNNN>.yaml`, where `<NNNN>` is `0001` for the first ensemble member, `0002` for the second, etc. If you set `shared_restart_file` to `.false.`, GOTM will looks for one restart file per ensemble member; these need to be named `restart_<NNNN>.nc`, where `<NNNN>` is `0001` for the first ensemble member, `0002` for the second, etc.

Note that if you want to use different restarts for the different ensemble members, GOTM needs to be configured to use restarts: set `restart/load` to `true` in `gotm.yaml`.

If you want different ensemble members to use different biogeochemical parameterizations, this can be achieved by pointing each member to a different FABM configuration file (by default they all use `fabm.yaml`). The path to the FABM configuration file can be set in `gotm.yaml`, as variable `yaml_file` under section `fabm`. Thus, you will need to set `shared_gotm_yaml` to `.false.` and have a `gotm_<NNNN>.yaml` file in place for each member as described above. In each `gotm_<NNNN>.yaml` file, you then set `fabm/yaml_file` to a member-specific value, e.g., `fabm_<NNNN>.yaml`.

## Generating restart files per ensemble member

If you want to use different initial states per ensemble member (`shared_restart_file=.false.` in `eat_gotm.nml`), you first need a restart file (`restart.nc`) for your stand-alone simulation. If you do not have this file yet, you can generate it by first running (part of) your setup with the normal GOTM executable. If you want the restart to reflect the model state at the very start, you should (temporarily!) set the stop time equal to the start time in `gotm.yaml` for the simulation in which you generate the restart file.

After you have the initial restart file, you can generate perturbation versions of it for each ensemble member. There are many different ways this could be done. EAT contains a simple example in which independent scale factors are applied to every variable that is part of the model state (and at every depth, for depth-explicit variables). These scale factors are drawn from a log-normal distribution. To try this, use [the `eatpy-gotm-gen` tool](https://github.com/BoldingBruggeman/eat/blob/main/eatpy/gotm/generate_ensemble.py), like this:

```
eatpy-gotm-gen restart restart.nc <N> --exclude z --exclude zi --exclude h
```

In the above, `<N>` specifies the number of ensemble members, which would be 10 for the example above. `--exclude` (or `-e`) specifies variables that should not be perturbed. Typically you will want to do this for variables associated GOTM's vertical coordinate, that is, `z`, `zi` and `h` as in the above.

**WARNING:**  upon completion, GOTM simulations overwrite the initial restart file(s) with the state of the model at the end of the simulation! Thus, you typically want to store your restart files separately, for instance in a subdirectory within your GOTM setup. You then copy these to your setup directory every time you want to start a simulation.

## Generating yaml configuration files per ensemble member

If you want to use different `gotm.yaml` configuration files per ensemble member (`shared_gotm_yaml=.false.` in `eat_gotm.nml`), you can generate these from a master `gotm.yaml` file. The value of selected parameters can then be drawn from some probability distribution. The [`eatpy-gotm-gen` tool](https://github.com/BoldingBruggeman/eat/blob/main/eatpy/gotm/generate_ensemble.py) can do this for you. For instance:

```
eatpy-gotm-gen yaml gotm.yaml 100 -p surface/u10/scale_factor 0.1 -p surface/v10/scale_factor 0.1
```

This uses `gotm.yaml` as master and from that generates 100 different files, one per ensemble member (`gotm_<NNNN>.yaml`). Each parameter specified with `-p` with be scaled with a factor drawn from a log-normal probability distribution. The standard deviation of this distribution is specified by the second part of the `-p` argument; in the above that s.d. is 0.1 (ln units) for both parameters. The mean of the scale factor distribution is 0 in ln units; thus, the median scale factor is 1, and the median for each parameter is equal to the original value in `gotm.yaml`. To use other distributions, you could customize [`eatpy-gotm-gen`](https://github.com/BoldingBruggeman/eat/blob/main/eatpy/gotm/generate_ensemble.py).

Note that `eatpy-gotm-gen` can operate used on any yaml file. Thus, it an also be used to generate different `fabm.yaml` files per ensemble member.

# Observations

## File format

Each type of observed variable (e.g., temperature, chlorophyll, oxygen concentration) must be described in a separate file. The format of this file depends on whether the variable is depth-independent (e.g., sea surface temperature, benthic detritus) or depth-dependent.

### Depth-independent variables

Each line of the observation file must contain tab-separated values for the time (GMT), the observed variable, and its standard deviation. For instance:

```
2015-05-01 12:00:00	11.12	0.32
```

This could describe an observed sea surface temperature of 11.12 °C (s.d. 0.32 °C) on 1 May 2015, at noon.

### Depth-dependent variables

Each line of the observation file must contain tab-separated values for the time (GMT), the depth at which the variable was observed (in meters above mean sea level), the observed variable, and its standard deviation. For instance:

```
2015-05-01 12:00:00	-15.	11.12	0.32
```

This could describe an observed temperature of 11.12 °C (s.d. 0.32 °C) at a depth of 15 m below mean sea level, on 1 May 2015, at noon. Note that as in GOTM, the depth axis is directed upwards, with a reference depth equal to mean sea level. The observed depth will therefore nearly always be negative (i.e., below mean sea level); the only exception is when sampling near the surface during high tide.

## Specifying the set of observed variables

When you perform data assimilation, the set of observations to use is set via command line arguments to `eatpy-filter`. Each observed variable is specified with a separate `--obs` argument (or `-o` in short), which must followed by the name of the variable as it is known to GOTM-FABM (the same name that would be used for that variable in GOTM's own NetCDF output), and then the path of the observation file. For instance:

```
-o temp[-1] cci_sst.dat
```

Note that in this case, the variable `temp` is followed by a depth index (`[-1]`). As usual in Python, negative indices count down from the end of the array. Thus `-1` specifies the last depth index. Since GOTM orders its depth axis from bottom to surface, this indicates the value of `temp` closest to the surface - i.e., the sea surface temperature. Note that because of this depth indexing, the `cci_sst.dat` file is expected to be [_depth-independent_](#depth-independent-variables).

## Additional options

You can direct `eatpy-filter` to only use observations from a specific time period. This can be useful if your observation file contains a time series that extends beyond the time period covered by your GOTM setup, or if you want to include a period during the simulation in which the model runs freely, for instance, in forecast-only mode after a period of data assimilation. To configure this, you can specify `--start` and/or `--stop`:

```
eatpy-filter --start "2016-01-01 12:00:00" --stop "2016-12-31 12:00:00" -o ...
```

# The data assimilation method

The PDAF data assimilation method is configured in the file `eat_pdaf.nml`, which _must_ be present in your GOTM setup directory. By default, this file contains:

```
&nml_filter_pdaf
   verbosity=1024 ! silent=64, fatal=128, error=256, warn=512, info=1024, debug=2048
/

&nml_config_pdaf
   filtertype=1,
   subtype=0
   screen=1,
   type_trans=0
   type_forget=0
   forget=1.0
   dim_cvec=-1,
   dim_cvec_ens=<ENSEMBLE_SIZE>,
   beta_3dvar=0.5
   type_opt=0
/
```

Namelist `nml_config_pdaf` specifies the PDAF configuration using the following settings:
* `filtertype`: (1) SEIK, (2) EnKF, (3) LSEIK, (4) ETKF, (5) LETKF, (6) ESTKF,
  (7) LESTKF, (8) LEnKF, (9) NETF, (10) LNETF, (12) PF, (13) 3DVAR
* `subtype`: Subtype of filter algorithm, specific to `filtertype`:
   * SEIK:
     (0) ensemble forecast; new formulation
     (1) ensemble forecast; old formulation
     (2) fixed error space basis
     (3) fixed state covariance matrix
     (4) SEIK with ensemble transformation
   * LSEIK:
     (0) ensemble forecast;
     (2) fixed error space basis
     (3) fixed state covariance matrix
     (4) LSEIK with ensemble transformation
   * ETKF:
     (0) ETKF using T-matrix like SEIK
     (1) ETKF following Hunt et al. (2007)
       There are no fixed basis/covariance cases, as
       these are equivalent to SEIK subtypes 2/3
   * LETKF:
     (0) LETKF using T-matrix like SEIK
     (1) LETKF following Hunt et al. (2007)
       There are no fixed basis/covariance cases, as
       these are equivalent to LSEIK subtypes 2/3
   * ESTKF:
     (0) standard ESTKF 
       There are no fixed basis/covariance cases, as
       these are equivalent to SEIK subtypes 2/3
   * LESTKF:
     (0) standard LESTKF 
       There are no fixed basis/covariance cases, as
       these are equivalent to LSEIK subtypes 2/3
   * LEnKF:
     (0) Standard form of EnKF with covariance localization
   * NETF:
     (0) standard NETF 
   * LNETF:
     (0) standard LNETF 
   * 3DVAR:
     (0) 3DVAR incremental with control variable transform
     (1) ensemble 3DVAR using LESTKF for ensemble transformation
     (4) ensemble 3DVAR using ESTKF for ensemble transformation
     (6) hybrid 3DVAR using LESTKF for ensemble transformation
     (7) hybrid 3DVAR using ESTKF for ensemble transformation
* `screen`: write screen output (1) for output, (2) add timings
* `type_trans`: Type of ensemble transformation
   * SEIK/LSEIK and ESTKF/LESTKF:
     (0) use deterministic omega
     (1) use random orthonormal omega orthogonal to (1,...,1)^T
     (2) use product of (0) with random orthonormal matrix with
         eigenvector (1,...,1)^T
   * ETKF/LETKF:
     (0) use deterministic symmetric transformation
     (2) use product of (0) with random orthonormal matrix with
         eigenvector (1,...,1)^T
* `type_forget`: Type of forgetting factor in SEIK/LSEIK/ETKF/LETKF/ESTKF/LESTKF
   (0) fixed
   (1) global adaptive
   (2) local adaptive for LSEIK/LETKF/LESTKF
* `forget`: Forgetting factor
* `dim_cvec`: Dimension of control vector (parameterized part). This *must* be provided for `filtertype` 13 with `subtype` 0/6/7.
* `dim_cvec_ens`: Dimension of control vector (ensemble part), by default equal to ensemble size [only used for `filtertype` 13 with `subtype` 1/4/6/7]
* `beta_3dvar`: Hybrid weight for hybrid 3DVAR [only used for `filtertype` 13 with `subtype` 6/7]
* `type_opt`: Type of optimizer

Currently, the following `filtertype` and `subtype` combinations have been tested:

* [Error Subspace Transform Kalman filter (ESTKF)](https://doi.org/10.1175/MWR-D-11-00102.1): `filtertype=6, subtype=0`
* 3DVAR incremental with control variable transform: `filtertype=13, subtype=0`. Extra settings are required as described in the next section.
* ensemble 3DVAR using ESTKF for ensemble transformation: `filtertype=13, subtype=4`. Extra settings are required as described in the next section.
* hybrid 3DVAR using LESTKF for ensemble transformation: `filtertype=13, subtype=7`. Extra settings are required as described in the next section.

## 3DVar

To use PDAF with 3D-Var, you need to provide custom routines for forward and adjoint covariance transformation (or their ensemble counterparts). This is done through a [plugin](#plugging-into-the-filter-to-add-new-functionality), implemented in a stand-alone Python file with the following template:

```python
from typing import Mapping, Any
import numpy as np
import eatpy.filter

class Cvt(eatpy.filter.CvtHandler):

    def initialize(self, variables: Mapping[str, Any], ensemble_size: int):
        # Here you might add logic to read the square root of the background covariance matrix (V) from file
        self.V = ...

    def cvt(self, iter: int, state: np.ndarray, v: np.ndarray) -> np.ndarray:
        """Forward covariance transformation for parameterized 3D-Var

        Args:
           iter: iteration of the optimization (1 for the first)
           state: state vector with shape (nstate,)
           v: control vector with shape (dim_cvec,)
              Note: dim_cvec is set in eat_pdaf.nml

        Returns:
           state vector increment with shape (nstate,)
        """
        return self.V @ v

    def cvt_adj(self, iter: int, state: np.ndarray, Vv: np.ndarray) -> np.ndarray:
        """Adjoint covariance transformation for parameterized 3D-Var

        Args:
           iter: iteration of the optimization (1 for the first)
           state: state vector with shape (nstate,)
           Vv: state vector increment with shape (nstate,)

        Returns:
           control vector with shape (dim_cvec,)
        """
        return self.V.T @ Vv

    def cvt_ens(self, iter: int, state: np.ndarray, v: np.ndarray) -> np.ndarray:
        """Forward covariance transformation for ensemble 3D-Var

        Args:
           iter: iteration of the optimization (1 for the first)
           state: ensemble state matrix with shape (nensemble, nstate)
           v: control vector with shape (dim_cvec_ens,)
              dim_cvec_ens defaults to nensemble but can be overridden in eat_pdaf.nml

        Returns:
           state vector increment with shape (nstate,)
        """
        if iter == 1:
            # Unbiased ensemble-based estimator of the square root of the background covariance matrix
            self.V_ens = (state - state.mean(axis=0)).T / np.sqrt(v.size - 1)
        return self.V_ens @ v

    def cvt_adj_ens(self, iter: int, state: np.ndarray, Vv: np.ndarray) -> np.ndarray:
        """Adjoint covariance transformation for ensemble 3D-Var

        Args:
           iter: iteration of the optimization (1 for the first)
           state: ensemble state matrix with shape (nensemble, nstate)
           Vv: state vector increment with shape (nstate,)

        Returns:
           control vector with shape (dim_cvec_ens,)
        """
        return self.V_ens.T @ Vv
```

For more information on what these routines should do, see the PDAF documentation: [cvt](https://pdaf.awi.de/trac/wiki/U_cvt), [cvt_adj](https://pdaf.awi.de/trac/wiki/U_cvt_adj), [cvt_ens](https://pdaf.awi.de/trac/wiki/U_cvt_ens), [cvt_adj_ens](https://pdaf.awi.de/trac/wiki/U_cvt_adj_ens).

To make EAT use your plugin, you need to specify it on the command line when calling `eatpy-filter`:

`eatpy-filter --plugin cvt.Cvt`

Here, we assume the plugin is implemented in the file `cvt.py`, placed in the same directory from where `eatpy-filter` is run.

# Plugging into the filter to add new functionality

The observations and the model state come together in the filter component (`eatpy-filter`). This is therefore the natural place to insert new functionality, for instance, applying transforms to selected variables (log, logit, etc.), saving or analyzing the model state before and after the data assimilation step, or preventing selected model variables from being changed by the filter. This is possible through **plugins**.

The filter component is written in Python (it in turn wraps [PDAF](https://pdaf.awi.de) for the actual filtering algorithms) and allows you to hook in your own custom Python code that receives all information on the observations, the model state and the filter - during every data assimilation step. This custom code is allowed to modify the model state and/or the observations in place; it can thus be used for a wide range of purposes.

An example of a relatively simple plug-in that prints statistics of temperature across the ensemble to screen:

```python
from typing import Mapping, Any
import datetime
import numpy as np
import eatpy.shared

class TestPlugin(eatpy.shared.Plugin):
    def initialize(self, variables: Mapping[str, Any], ensemble_size: int):
        self.logger.info("The model state consists of the following variables: {}".format(", ".join(variables)))
        self.temp = variables["temp"]

    def before_analysis(self, time: datetime.datetime, state: np.ndarray, iobs: np.ndarray, obs: np.ndarray, filter: eatpy.shared.Filter):
        temp = self.temp["data"]  # shape: nmember x nz
        sd = np.std(temp, axis=0)
        self.logger.info("{} before analysis:".format(time))
        self.logger.info("  Temperature range: {} - {}".format(temp.min(), temp.max()))
        self.logger.info("  Temperature s.d. across the ensemble: {} - {}".format(sd.min(), sd.max()))

    def after_analysis(self, state: np.ndarray):
        temp = self.temp["data"]  # shape: nmember x nz
        sd = np.std(temp, axis=0)
        self.logger.info("after analysis:")
        self.logger.info("  Temperature range: {} - {}".format(temp.min(), temp.max()))
        self.logger.info("  Temperature s.d. across the ensemble: {} - {}".format(sd.min(), sd.max()))
```

The above methods in short:

* `initialize` will be called upon start-up with information about the variables that are part of model state. This information includes the start position of the variable in the state array and its length - both used in above example - as well as metadata such as the variable's long name and units.
* `before_analysis` is called after all ensemble members [GOTM instances] have updated their state by time-integrating to the time of the next observation(s). This is the forecast state, supplied by the `state` argument (shape: `<NENSEMBLE>, <NSTATE>`). Observations are also supplied as the observed values (`obs`), along with their mapping to indices into the state array (`iobs`). Finally, the filter object is provided, which in the future may be used to send additional information to PDAF.
* `after_analysis` is called after the filter has updated the model state. This is the analysis state, supplied by the `state` argument. 
Between calls to `initialize`, `before_analysis` and `after_analysis`, you can store any information you like as part of your plugin. This allows you, for instance, to store a copy of the forecast state or the observations for use during `after_analysis`. This information could then be used to compute derived variables, such as the innovation vector.

You should place your plug-in code in a separate Python file (i.e., outside EAT), in a location that can be accessed by Python when run from your GOTM setup directory. The file must have extension `.py`. You can then direct the filter component to activate your plugin using the `--plugin` (`-p`) command line argument. For instance, if your script is called `test_plugin.py` and it is located inside your GOTM setup directory, you can run the filter with:

`eatpy-filter --plugin test_plugin.TestPlugin`

Here, `test_plugin` is the name of your Python module (the name of your Python file), whereas `TestPlugin` is the name of your plug-in class inside this file. The latter must inherit from `eatpy.shared.Plugin`. In the above example, the plug-in is specified as a Python class. You can also specify it as an instance of such a class, in which case you can provide arguments to your class. Examples of this are given in [the next section](#example-plug-ins).

If you use multiple plugins, their `before_analysis` methods will be called in the order you specify the plug-ins on the command line. This is important, as individual plugins may modify the value of the model state or the observations. The next plug-in in line will then see that modified state. The order of the plug-ins calls is reversed when `after_analysis` is called, which means that you could use an "inner" plugin (specified last on the command line) to e.g. log-transform a state variable (i.e., the forecast state and observations are transformed in `before_analysis`; the transform is then reversed for the analysis state in `after_analysis`), while all other plugins see the untransformed values of the variable.

## Example plug-ins

EAT already includes two plug-ins:

* [`eatpy.output.NetCDF`](../blob/main/eatpy/output.py) writes the forecast and analysis states for all ensemble members to NetCDF. It can be specified on the command line with `--plugin "eatpy.output.NetCDF(<FILEPATH>)"`, where `<FILEPATH>` is the location of the NetCDF file that you want to save the states to (the file name, with optionally a directory prefixed). As this a commonly used feature, there is a quicker way to specify this on the command line: `--output <FILEPATH>` or `-o <FILEPATH>`.
* [`eatpy.transform.Log`](../blob/main/eatpy/transform.py) log-transforms one or more model variables, and any associated observations, before they are presented to the PDAF filter algorithm. The reverse transform is then applied to the updated state returned by the filter, so that the model always sees the untransformed values. It can be specified on the command line with `--plugin "eatpy.transform.Log(<VARIABLE1>[, <VARIABLE2>[, ...]])"`, where `<VARIABLE1>`, `<VARIABLE2>` etc. are the names of model variables you want to transform.
* [`eatpy.plugins.Select`](../blob/main/eatpy/plugins/select.py) selects a subset of state variables that will be updated by the data assimilation step. You can either name the variables to include (in which case all variables are excluded by default), or the variables to exclude (in which case all variables are included by default). The former is done with `--plugin "eatpy.plugins.Select(include=('<VARIABLE1>', '<VARIABLE1>', ...))"`, the latter with `--plugin "eatpy.plugins.Select(exclude=('<VARIABLE1>', '<VARIABLE1>', ...))"`. You can also use wildcards, e.g., `--plugin "eatpy.plugins.Select(include='P?_*')"`.

You can use these examples to develop custom functionality. For instance, a plugin that limits the state update to a subset of variables, and log-transforms some of those, could look like:

```python
from typing import Mapping, Any
import datetime
import eatpy.shared
import numpy as np

# state variables that the DA scheme is allowed to manipulate
kept_vars = ["temp", "salt", "P1_chl", "P2_chl", "P3_chl", "P4_chl"]

# state variables that need to be log-transformed
logtransformed_vars = ["P1_chl", "P2_chl", "P3_chl", "P4_chl"]

class MyPlugin(eatpy.shared.Plugin):
    def initialize(self, variables: Mapping[str, Any], ensemble_size: int):
        self.logvars = []
        for name in list(variables):
            if name not in kept_vars:
                del variables[name]
            elif name in logtransformed_vars:
                self.logvars.append(variables[name])

    def before_analysis(self, time: datetime.datetime, state: np.ndarray, iobs: np.ndarray, obs: np.ndarray, obs_sds: np.ndarray, filter: eatpy.shared.Filter):
        for info in self.logvars:
            start, stop = info["start"], info["stop"]
            affected_obs = (iobs >= start) & (iobs < stop)
            if affected_obs.any():
                obs[affected_obs] = np.log10(obs[affected_obs])
            info["data"][...] = np.log10(info["data"])

    def after_analysis(self, state: np.ndarray):
        for info in self.logvars:
            info["data"][...] = 10. ** info["data"]
```