**How to set up python on Mac**

1. Install anaconda (this will make your life so much easier to install and update the python libraries)

- Go to Anaconda download page [Anaconda](https://www.continuum.io/downloads)
![Anaconda web site](https://github.com/JeanBilheux/python_101/blob/master/screenshots/Anaconda.png)

- Select the right version of Anaconda to download for your system
![Anaconda version](https://github.com/JeanBilheux/python_101/blob/master/screenshots/Anaconda_osx.png)

- Once the download completed, install Anaconda by double clicking file downloaded
![installer OSX](https://github.com/JeanBilheux/python_101/blob/master/screenshots/installer_anaconda_oxs.png)

2. Create a python environment

- Start a terminal session
![terminal](https://github.com/JeanBilheux/python_101/blob/master/screenshots/terminal_in_osx.png)

- Create your python 3.5 environment. Feel free to pick a good environment name, I will call it *my_environmnet*

 > conda create -n my_environment python=3.5 pandas numpy matplotlib pyqt pillow jupyter

![python environment](https://github.com/JeanBilheux/python_101/blob/master/screenshots/terminal_env_osx.png)

Press **Y** to accept the installation and be patient as the various packages, and their dependencies are installed. 

- Once the installation of the new python environment is completed, the terminal tells you how to activate this new environment.
![activate environment](https://github.com/JeanBilheux/python_101/blob/master/screenshots/osx_activate_environment.png)

 > source activate my_environment

3. You can now check your installation by starting the **jupyter notebook**

 > jupyter notebook

![jupyter test](https://github.com/JeanBilheux/python_101/blob/master/screenshots/jupyter.png)

4. Test your system

> start any of the notebook available

The top right corner should indicate the python environment your created (**my_environment**). If it does not 
Change the kernel by going to

> Kernel > Change Kernel > Python [conda env:my_environment]

![change kernel](https://github.com/JeanBilheux/python_101/blob/master/screenshots/osx_wrong_kernel.png)





