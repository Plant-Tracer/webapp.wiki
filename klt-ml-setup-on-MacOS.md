Here's what I've done so far to setup for klt/ml on MacOS Ventura 13.4.1 (assuming a fresh-ish MacOS install):
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew update && brew upgrade
# consider instead installing pyenv and/or conda for Jupyter? Hmm.
brew install python3
brew install jupyterlab
brew install python-tk
cd klt/ml
jupyter lab
Browse to localhost:8888
Open PAT.ipynb
Launcher — Console - Python3 (ipykernel)
!pip3 install numpy opencv-python torch torchvision PIL tk matplotlib pandas
```
I got a 
```
ModuleNotFoundError: No module named '_tkinter'
```
at this point, and that was mysterious. I restarted JupyterLab and the error went away. So maybe installing the python packages before starting JupyterLab would have worked better, assuming that both the command line python environment and the Juptyer Python kernel are using the same package repository.

Note: this wiki page should be in the klt repo's Wiki, but there isn't one yet.