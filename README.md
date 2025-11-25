# Neuro-Symbolic Reinforcement Learning for Robotics

A repository with supplemental material for the paper *Neuro-Symbolic Reinforcement Learning for Robotics*.


## Contents

This repository contains:
	
- the implementation of our neuro-symbolic system (the directory nesyrl),
- the experimentation scripts (the directory experiments),
- the logs from our experiments (the directory results),
- the learning progressions from our experiments in terms of the success rates and episode
  lengths for selected configurations (the directory figures), and
- the recordings of several test episodes from our experiments with the controller and the
  combined meta-controller/controller model (the directory recordings).


## Installation

These instructions provide a guide to create a conda virtual environment (nesyrl). Setting up this
environment is required to use our implementation (package nesyrl). We tested our implementation
under (mini)conda 25.1.1.

The environment nesyrl can be created as follows:

1. Install conda if this has not yet been done (for example, see https://www.anaconda.com/docs/getting-started/miniconda/install).

2. Create the environment nesyrl from YML with the necessary dependecies installed:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```conda env create -f nesyrl.yml```

3. Activate the environment nesyrl:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```conda activate nesyrl```

4. Install the package nesyrl:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```python -m pip install -e nesyrl```


## Running Experiments

Once the environment nesyrl is prepared, our experiments can be run as follows:

1. Activate the environment nesyrl:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```conda activate nesyrl```

2. With the top directory of this appendix as the current working directory, run the chosen
   experiment:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```python experiments/<level>/<set>/<experiment>.py <arguments>```

   The values of the parameters ```<level>```, ```<set>```, ```<experiment>```, and ```<arguments>``` depend on the
   selected experiment.
