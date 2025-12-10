[Install VS code and follow local instructions to set up](https://code.visualstudio.com/download)

Within the terminal in VS Code, run the command pip --version to check that pip (the module installer) is present. If you do not have pip (most python installers add it automatically), run the command python -m ensurepip --upgrade.

Within that repo is a requirements.txt files. In the terminal of VScode, pip install -r requirements.txt
Note: that this requirements file is relatively old, so it is possible new packages are also needed. While running scripts, if you receive an error “ModuleNotFoundError: No module named [module]”, install that module (pip install [module]) and let us know so we can update the requirements.