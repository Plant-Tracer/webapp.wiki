Here's what I've done so far to setup for klt/ml on MacOS Ventura 13.4.1:
```
brew install jupyterlab
brew install python-tk
cd klt/ml
jupyter lab
Browse to localhost:8888
Open PAT.ipynb
Launcher — Console - Python3 (ipykernel)
!pip3 install numpy opencv-python torch torchvision PIL tk matplotlib pandas
```
I'm getting this, though:
```
File /opt/homebrew/Cellar/python@3.11/3.11.5/Frameworks/Python.framework/Versions/3.11/lib/python3.11/tkinter/__init__.py:38
     35 import sys
     36 import types
---> 38 import _tkinter # If this fails your Python may not be configured for Tk
     39 TclError = _tkinter.TclError
     40 from tkinter.constants import *

ModuleNotFoundError: No module named '_tkinter'
```
Stuck here for now 