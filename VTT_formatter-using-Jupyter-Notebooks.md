## VTT_formatter and Jupyter Notebooks
VTT_formatter is a python package that can be executed using python in the command line or through an interface such as a [Jupyter Notebook](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/what_is_jupyter.html). Jupyter Notebooks are human-readable documents which contain both computer code and text elements allowing the project to be documented, executed and analysed in one view. 

## Using Jupyter Notebooks

### Using Microsoft Azure Notebooks (recommended)
Jupyter Notebooks can be run on a local machine (see below) or alternatively can be run remotely using Microsoft's cloud platform Azure. Using [Azure Notebooks](https://notebooks.azure.com/#) allows you to access your notebooks from anywhere as they are stored on a remote server which you log into using your credentials.

* Head to the [Azure Notebooks website](https://notebooks.azure.com/#)
* Select **sign in** from the top right hand corner and log in using your existing Microsoft credentials or create an account
* Select **My Projects** from the top bar
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Azure1.png"/>



### Using Jupyter locally through Anaconda
Jupyter Notebooks can be set up locally on an individual computer by installing [Anaconda](https://www.anaconda.com/distribution/#download-section) (for Windows select Python 3.7 version, 64-Bit Graphical Installer (546 MB)). 
Once installed select Anaconda prompt from the windows menu.
Create a conda environment by typing `conda create -n env_name` in the prompt where `env name` is the name of your python environment. 
Install jupyter by typing `conda install jupyter` which will install the jupyter project.
To access notebooks, type `jupyter notebook` into the prompt which will open a view of your files in your web browser where you can then choose to open and run a new Jupyter Notebook. 


 

