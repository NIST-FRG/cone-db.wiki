## Starting Up

[Install VS Code and follow local instructions to set up](https://code.visualstudio.com/download)

[Install Python 3.12.10 for using a 64 bit installer for both Windows and Mac](https://www.python.org/downloads/release/python-31210/)

Open VS Code, then select File/Open Folder. Open the cone-db root folder.
In the extensions tab on the left sidebar (4 squares with the top right rotated 45 degrees), look up and download the Python extension (it is the most popular one).

Open the terminal in VS code (Ctrl + `). You should be in the cone-db directory, if not, change directories to enter it.

## Setting Up a Virtual Environment
To avoid package conflicts and to ensure everyone is running the same packages, we are going to set up a virtual environment to run whenever you are in the cone-db. This means that you can run python here without the influence of anything you installed globaly.

In your VS-code terminal, enter the command.

```
python -m venv venv (Windows)
python3 -m venv venv (Mac)
```

This creates the virtual environment. To have this environment run every time you open the directory, enter

```
mkdir .vscode
```
to generate the folder that will store your enviornment settings file.

Within this folder, create a file called "settings.json." Copy the following text, where ${workspaceFolder} is the path to your cone-db directory.

{
    "python.defaultInterpreterPath": "${workspaceFolder}/venv/bin/python",
    "python.linting.enabled": true,
    "python.formatting.provider": "black",
    "editor.formatOnSave": true
}

Kill and reopen your terminal in VS Code. After a moment, a green (venv) should show up next to your command line.

To install the required packages, enter the command:

```
python -m pip install -r requirements.txt (Windows)
python3 -m pip install -r requirements.txt (Mac)

```
