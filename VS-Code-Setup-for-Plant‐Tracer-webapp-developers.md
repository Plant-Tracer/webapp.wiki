* Make sure you have previously installed git on your machine, and that you have selected a folder in which to clone repositories. One suggestion for MacOS and Linux users: $HOME/git
* [Setup VS Code for your OS platform](https://code.visualstudio.com/docs/setup/setup-overview)
* Setup to work with Python 3 in VS Code following the instructions [here](https://code.visualstudio.com/docs/python/python-tutorial) noting the following specifics:
    * Install Python 3. Check in workflows/continuous-integration-pip.yml jobs:build:strategy:matrix:python-version of the branch you are working in for the version you will need
    * Install the VS Code Python extension
    * Using the VS Code Python: Create Environment... command, create a virtual environment for your Python interpreter, and for dependencies, select the appropriate versions of requirements.txt and lib/ctools/requirements.txt for your OS platform.
* Clone and open this repository in VS Code:
    * If you have already cloned the webapp repository locally, then File > Open Folder to your local repository's folder.
    * If you want to use the VS Code Git extension to start working with the code, then [clone this repository with VS Code](https://code.visualstudio.com/docs/sourcecontrol/overview#_cloning-a-repository).

