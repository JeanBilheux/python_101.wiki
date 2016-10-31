How to set up github on Windows

1. Download and install the command line version of [github](https://git-scm.com/book/en/v2/Getting-Started-The-Command-Line)

![github command line for windows](https://github.com/JeanBilheux/python_101/blob/master/screenshots/github_cml_windows.png)

![step2 of installing github cml](https://github.com/JeanBilheux/python_101/blob/master/screenshots/cml_github_2.png)

2. Start the github terminal
![git launcher](https://github.com/JeanBilheux/python_101/blob/master/screenshots/git_back_launcher.png)
![git cml](https://github.com/JeanBilheux/python_101/blob/master/screenshots/git%20cml%20.png)

3. Remember to activate the python environment your previously created
> source activate py35

4. Clone a git hub repository. For this example, we are going to clone the following repository (https://github.com/JeanBilheux/ResonanceImaging)

First, make sure you are at the right location where you want your repository to be cloned (copied) on your hard drive
> cd ~/          # to move to *home* folder
> mkdir git      # create *git* folder
> cd git         # move inside *git* folder

> git clone https://github.com/JeanBilheux/ResonanceImaging

5. To "play" with that new repository via a notebook
> jupyter notebook 

![jupyter in action](https://github.com/JeanBilheux/python_101/blob/master/screenshots/jupyter%20in%20action.png)







