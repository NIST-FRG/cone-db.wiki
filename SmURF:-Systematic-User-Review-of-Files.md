### Overview
The Cone Calorimeter was developed in 1982 as a mechanism to calculate the heat released by a burning material through oxygen consumption calorimetry. The Cone has since become ubiquitous in the field of Fire Protection Engineering, with thousands of tests being performed by dozens of institutions in the subsequent decades. The purpose of the SmURF process is to incorporate these years of data into a centralized repository. Raw test data will be parsed into a uniform format, repaired when nescessary, and linked to the publication it was collected for.Key features and statistics of the data will also be calculated.


### Getting Started
0. Create a Github User Account
1. [Install Git Bash; Fork and clone the cone-db repo](https://github.com/NIST-FRG/cone-db/wiki/Git-Notes-Getting-Started)
2. [Install Python 3.13](https://www.python.org/downloads/)
3. [Install VS code and follow local instructions to set up](https://code.visualstudio.com/download)
4. Within the terminal in VS Code, run the command `pip --version` to check that pip (the module installer) is present. If you do not have pip (most python installers add it automatically), run the command `python -m ensurepip --upgrade`. 
5. Within that repo is a requirements.txt files. In the terminal of VScode, pip install -r requirements.txt
    * Note: that this requirements file is relatively old, so it is possible new packages are also needed. While running scripts, if you receive an error “ModuleNotFoundError: No module named [module]”, install that module (pip install [module]) and let us know so we can update the requirements.

### Structure of the Database
Add 3-4 line overview of what's here, link the text below to a new wiki-page 

<move text below to new wiki page>
The cone database repository generally consists of two stages of data for each test: **Parsed** and **Prepared-Final**
- Every test consists of two files: a csv data file located in the folder **Exp-Data_Parsed** or **Exp-Data_Prepared_Final** and a json metadata file stored within the **Parsed** or **Prepared-Final** subfolder of the **Metadata** folder.
- **Parsed** data is pulled from device/source specific data files with that file's original test name
- **Prepared-Final** data has undergone the SmURF process, during which it is given a unique, uniformly formatted test name that can be processed within the greater Material Flammability Database
- For a more detailed description of the data processing workflow, see the [Scripts README](https://github.com/NIST-FRG/cone-db/blob/main/scripts/README.md)
<move text above to new wiki page>

### Daily Workflow
The general day-of workflow for SmURFing is described: [link to wiki page]
<move text below to new wiki page>
The general workflow for SmURFing is as follows:
- Beginning of Day: In Git Bash, fetch/merge the up-to-date version of the NIST-FRG/cone-db repo to your computer
- To access the data explorer, <ins>Navigate the terminal to /cone-db/scripts/Cone_Explorer</ins> and run:
```
python -m streamlit run Cone_Main.py
```
- Navigate to the **SmURF Editor** page on the sidebar of the streamlit website, and click `Import Data` to pull a copy of the updated repository data to your local explorer.
- SmURF files: correct metadata, adjust data, link to reports, generate material ID, note as a bad test. Save your edits in the explorer throughout the day.
- End of Day: Wrap up SmURFing any tests that are still being done. Do NOT leave a test midway through review overnight, as this will lead to potential merge conflicts. Instead, finish a test or revert it to Parsed. Export all tests you have modified to the Prepared-Final Stage.
- Push your edited files up to the GitHub website. In the comments of your pull request, write a summary of what you have done for record keeping. For example, if you delete a file, write "Test #### deleted because *reason*." If a file is SmURFed successfully, write "Test #### connected to x report, SmURF to file *filename*".
- Merge the pull request for other users to pull in the next day
- More detailed instructions on how to use the SmURF Editor and data explorer as a whole are located in the [Explorer README](https://github.com/NIST-FRG/cone-db/blob/main/scripts/Cone_Explorer/README.md)
<move text above to new wiki page>