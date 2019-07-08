## VTT_formatter and Jupyter Notebooks
VTT_formatter is a python package that can be executed using python in the command line or through an interface such as a [Jupyter Notebook](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/what_is_jupyter.html). Jupyter Notebooks are human-readable documents which contain both computer code and text elements allowing the project to be documented, executed and analysed in one view. 

## Using Jupyter Notebooks

### Using Microsoft Azure Notebooks (recommended)
Jupyter Notebooks can be run on a local machine (see below) or alternatively can be run remotely using Microsoft's cloud platform Azure. Using [Azure Notebooks](https://notebooks.azure.com/#) allows you to access your notebooks from anywhere as they are stored on a remote server which you log into using your credentials.

* Head to the [Azure Notebooks website](https://notebooks.azure.com/#)

* Select **sign in** from the top right hand corner and log in using your existing Microsoft credentials or create an account

* Select **My Projects** from the top bar
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Azure1.png"/>
<br/>
<br/>
<br/>

* Select New Project
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Azure2.png"/>
<br/>
<br/>
<br/>

* Define the project name and ID
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Azure3.png"/>
<br/>
<br/>
<br/>

* Upload your WEBVTT transcript from your computer
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Azure4.png"/>
<br/>
<br/>
<br/>

* Open a new Jupyter Notebook
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Azure5.png"/>
<br/>
<br/>
<br/>

* Name the notebook and select either `python 3.5` or `python 3.6`
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Azure6.png"/>
<br/>
<br/>
<br/>

* This should open a Jupyter Notebook which looks like
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Azure7.png"/>
<br/>
<br/>
<br/>

* Write the following in each cell, where `filename =` the name of the `.vtt` file you uploaded previously. Click run following each completed line

<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Azure8.png"/>
<br/>
<br/>
<br/>

* This will run the code and create the reformatted `.txt` file in the folder
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Azure9.png"/>
<br/>
<br/>
<br/>

* The reformatted `.txt` file can then be downloaded back onto your local machine.
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Azure10.png"/>
<br/>
<br/>
<br/>

### Using Jupyter locally through Anaconda
Jupyter Notebooks can be set up locally on an individual computer by installing [Anaconda](https://www.anaconda.com/distribution/#download-section) (for Windows select Python 3.7 version, 64-Bit Graphical Installer (662 MB)). Follow the instructions for the install keeping the default settings, this will install Anaconda on the `C:` drive. 

* Once installed select Anaconda prompt from the windows menu.
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Anaconda1.png"/>
<br/>
<br/>
<br/>

* Create a conda environment by typing `conda create -n env_name` in the prompt where `env name` is the name of your python environment. Type `y` when prompted.
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Anaconda2.png"/>
<br/>
<br/>
<br/>

*Activate conda environment by typing `conda activate env_name`
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Anaconda3.png"/>
<br/>
<br/>
<br/>

* Install jupyter by typing `conda install jupyter` which will install the jupyter project.
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Anaconda4.png"/>
<br/>
<br/>
<br/>

* To access notebooks, type `jupyter notebook` into the prompt.
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Anaconda5.png"/>
<br/>
<br/>
<br/>

* This will open a view of your files in your web browser where you can then navigate to a folder in which you wish to start a new notebook
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Anaconda6.png"/>
<br/>
<br/>
<br/>

* Select `new` --> `python 3`
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Anaconda7.png"/>
<br/>
<br/>
<br/>

* Run through the Jupyter notebook as described for Azure Notebooks however locally `filename = ` the full path to where the `.vtt` file is stored. 
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Anaconda8.png"/>
<br/>
<br/>
<br/>

The generated `.txt` file will be in the same directory as the original `.vtt` file. 
<br/>
<img src="https://github.com/georgiewellock/VTT_formatter/blob/master/figures/Anaconda9.png"/>
<br/>
<br/>
<br/>

 

