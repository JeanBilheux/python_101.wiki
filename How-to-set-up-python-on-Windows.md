**How to set up python on Windows**

1. Install anaconda (this will make your life so much easier to install and update the python libraries)

- Go to Anaconda download page [Anaconda](https://www.continuum.io/downloads)
![Anaconda web site](https://github.com/JeanBilheux/python_101/blob/master/screenshots/Anaconda.png)

- Select the right version of Anaconda to download for your system
![Anaconda version](https://github.com/JeanBilheux/python_101/blob/master/screenshots/Anaconda_2.png)

- Once the download completed, double click the *.exe file and follow the instructions
![Anaconda installed](https://github.com/JeanBilheux/python_101/blob/master/screenshots/Anaconda_3.png)

2. Create a python environment

- Start a terminal session by typing the following command in the search box 
![prompt](https://github.com/JeanBilheux/python_101/blob/master/screenshots/prompt.png)

- Create your python 3.5 environment. Feel free to pick a good environment name, I will call it *py35*

 > conda create -n py35 python=3.5 pandas numpy matplotlib pyqt
![environment](https://github.com/JeanBilheux/python_101/blob/master/screenshots/create_environment.png)

Press **Y** to accept the installation and be patient as the various packages, and their dependencies are installed. 

- Once the installation of the new python environment is completed, the terminal tells you how to activate this new environment.
![environment_completed (https://github.com/JeanBilheux/python_101/blob/master/screenshots/environment_completed.png)

 > source activate py35

3. You can now check your installation by starting the **jupyter notebook**

 > jupyter notebook

![jupyter test](https://github.com/JeanBilheux/python_101/blob/master/screenshots/jupyter.png)

4. Test your system

> start any of the notebook available

The top right corner should indicate the python environment your created (**py35**). If it does not (like in the following case)

![wrong kernel](https://github.com/JeanBilheux/python_101/blob/master/screenshots/wrong_kernel.png)

Change the kernel by going to

> Kernel > Change Kernel > Python [conda env:py35]

![how to change kernel](https://github.com/JeanBilheux/python_101/blob/master/screenshots/change_kernel.png)

Then the right kernel should be correctly listed in the top right corner

![Right corner](https://github.com/JeanBilheux/python_101/blob/master/screenshots/right_kernel.png)



