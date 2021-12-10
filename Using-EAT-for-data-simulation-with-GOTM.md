# Installing

You will need the [Anaconda Python distribution](https://www.anaconda.com/products/individual). On many systems that is already installed: try running `conda --version`.
If that fails, you may need to load an anaconda module first: try `module load anaconda` or `module load anaconda3`. If that still does not give you a working `conda` command,
you may want to install [Miniconda](https://docs.conda.io/en/latest/miniconda.html).

Now make sure your conda environment is initialized:

```
conda init bash
```

This needs to be done just once, as it modifies your `.bashrc` that is sourced every time you login.
After this, restart your shell by logging out and back in.

Now obtain the repository with setups and scripts:

```
git clone --recursive https://github.com/BoldingBruggeman/eat.git
cd seamless-notebooks
conda env create -f environment.yml
conda activate eat
bash ./install
```

# Staying up to date

To update this repository *including its submodules (FABM, ERSEM, PISCES, etc.)*, make sure you are in the `eat` directory and execute:

```
conda activate eat
git pull --recurse-submodules
git submodule update --init --recursive
conda env update -f environment.yml
bash ./install
```

The last two commands update the conda (Python) environment and compile EAT, respectively.
Depending on the changes in the repository, they may not be needed, but there is no harm in running them just in case - it just takes a little longer.

# Running

To begin, you need a working GOTM setup and observations that you would like to assimilate.

EAT is MPI-based and has separate processes for observation handling, the data assimilation filter, and the ensemble members that perform the model simulation. You start all of these at once with the `mpiexec` command: 

```
mpiexec -np 1 eat_obs_gotm.py --start "2016-01-01 12:00:00" --stop "2019-12-31 12:00:00" -o temp[-1] cci_sst.dat  : -np 1 eatpy-filter : -np 10 eat_model_gotm
```
