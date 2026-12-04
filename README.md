# MALIS Project 2: Reinforcement Learning and Decision Processes

Code for MALIS Project 2 by Soulaimen (log `bouazza`), Shubham Kumar (log `kumarsh`) and Adhitya (log `kanakara`). `agents.py` contains the planning and learning agents, and `experiment.ipynb` runs the experiments and evaluations presented in the report.

## Prerequisites

| Tool | Version | Check |
|---|---|---|
| conda (Miniforge, Miniconda or Anaconda) | Any recent version | `conda --version` |

The environment below installs Python 3.12, NumPy, Matplotlib and Jupyter. No other package is required for the project. Installing Conda and the packages requires an internet connection.

### Install conda

Skip this step if `conda --version` already prints a version. The commands below install Miniforge, a free and lightweight Conda distribution, in your home folder.

On macOS or Linux, in a terminal:

```bash
cd ~

# Download the Miniforge installer for this computer
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"

# Install Miniforge
bash "Miniforge3-$(uname)-$(uname -m).sh" -b

# Make conda available in new terminals
~/miniforge3/bin/conda init "$(basename "$SHELL")"

# Delete the installer
rm "Miniforge3-$(uname)-$(uname -m).sh"
```

Close the terminal and open a new one. Run `conda --version` to verify the installation.

On Windows, in Command Prompt (`cmd.exe`):

```cmd
cd %UserProfile%

rem Download the Miniforge installer
curl -L -O https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Windows-x86_64.exe

rem Install Miniforge
start /wait "" Miniforge3-Windows-x86_64.exe /InstallationType=JustMe /RegisterPython=0 /S /D=%UserProfile%\Miniforge3

rem Delete the installer
del Miniforge3-Windows-x86_64.exe

rem Make conda available in this window
%UserProfile%\Miniforge3\Scripts\activate.bat
```

Run the commands in the following sections in the same Command Prompt window. In a new window, activate Conda again using the last command above.

**Note**

In Windows Command Prompt, use `cd /d <submission folder>` instead of `cd <submission folder>` if the submission folder is on another drive.

## Setup

Unzip the project submission, then run these commands. Replace `<submission folder>` with the folder containing `agents.py`.

```bash
cd <submission folder>

# Create the environment
conda create -n malis python=3.12 numpy matplotlib jupyter -y

# Activate the environment
conda activate malis
```

## Running the experiments

Run the following commands from the project folder:

```bash
cd <submission folder>

# Activate the environment
conda activate malis

# Execute the notebook from beginning to end and save the outputs
jupyter nbconvert --to notebook --execute experiment.ipynb --output experiment.ipynb
```

To work interactively, open the notebook in Jupyter:

```bash
jupyter notebook experiment.ipynb
```

Alternatively, open `experiment.ipynb` in Google Colab and execute the notebook using **Runtime → Run all**.

## Configuration

The notebook expects the following files in the project folder:

| Path | Content |
|---|---|
| `trip.py` | Provided fishing-trip simulator |
| `agents.py` | BestPlan, Q-learning and SARSA agent implementations |
| `experiment.ipynb` | Notebook containing the experiments and evaluations |
| `report.pdf` | Final project report, when included in the submission |

The project investigates the fishing-trip environment using Markov Decision Processes and reinforcement learning.

The experiments cover:

- **Dynamic Programming:** Backward planning to determine an optimal fishing strategy.
- **Towing Cost Experiments:** Evaluating the effect of different towing costs on the optimal strategy.
- **Q-learning:** Learning a fishing strategy through interaction with the simulator.
- **Exploration Experiments:** Studying the effects of practice days, exploration rates and initial values.
- **Stormy Bay:** Evaluating learning strategies in the stormy fishing environment.
- **Q-learning vs SARSA:** Comparing fixed and decaying exploration strategies over repeated training days.

The experiments use Team 23's fishing bay. The notebook contains the corresponding results, learned routes and performance comparisons.

## Cleanup

```bash
# Deactivate the environment
conda deactivate

# Remove the environment
conda env remove -n malis -y
```

If you installed Miniforge specifically for this project and no longer need it, you can uninstall it.

On Windows, open Settings → Apps, find Miniforge3 and uninstall it.

## About

MALIS Project 2: Reinforcement Learning and Decision Processes.

Team 23.
