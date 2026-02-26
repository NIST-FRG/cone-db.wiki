### Overview
The Cone Calorimeter was developed in 1982 as a mechanism to calculate the heat released by a burning material through oxygen consumption calorimetry. The Cone has since become ubiquitous in the field of Fire Protection Engineering, with thousands of tests being performed by dozens of institutions in the subsequent decades. The purpose of the SmURF process is to incorporate these years of data into a centralized repository. Raw test data will be parsed into a uniform format, repaired when necessary, and linked to the publication it was collected for. Key features and statistics of the data will also be calculated.


### Getting Started
0. Create a Github User Account
1. [Install Git Bash; Fork and clone the cone-db repo](https://github.com/NIST-FRG/cone-db/wiki/Git-Notes-Getting-Started)
2. [Install Python 3.12](https://www.python.org/downloads/release/python-31210/)
3. Follow [these instructions](https://github.com/NIST-FRG/cone-db/wiki/VS-Code---Python-Setup) to install and set up VS Code

### Role of SmURF in Data Processing
The cone database repository consists of two stages of data for each test: **Parsed** and **Prepared-Final**
- **Parsed** data is pulled directly from the legacy/external data files. Naming conventions are inconsistent.
- During the SmURF process, **Parsed** files are reviewed, modified, and renamed for export to the **Prepared-Final** stage, where they can be incorporated into the greater Material Flammability Database.
- For a more detailed description of the data processing workflow, see the [Scripts README](https://github.com/NIST-FRG/cone-db/blob/main/scripts/README.md)

### Daily Workflow
The general workflow for SmURFing is as follows:
The daily workflow for SmURFing is as follows:
- Beginning of Day: In git bash (or terminal on Mac), cd into the cone-db directory, and pull in any upstream changes using the following command. Any changes to the scripts or files SmURFed by others will be brought into your local repo.
```
git pull upstream main
```
- Enter the cone-db directory directory in your VS code terminal. Your virtual environment (refer to the [VS Code Python Setup](https://github.com/NIST-FRG/cone-db/wiki/VS-Code---Python-Setup) page of the wiki) should activate automatically. You will know it is active if a green "(venv)" shows up next to your command line in the terminal. If it does not, run the following command. Replace <path_to_your_conedb> with the rest of the file path.
```
& <path_to_your_conedb>\cone-db\venv\Scripts\Activate.ps1  
```
- From the root cone-db directory, enter the Cone Explorer subdirectory.
```
cd scripts/Cone_Explorer
```
- Start up the explorer by running the command.
```
python -m streamlit run Cone_Main.py (windows)
python3 -m streamlit run Cone_Main.py (Mac)
```
- On the explorer website, go to the SmURF Editor tab and click the "Import Data To Explorer" button. This button will pull the up-to-date versions of test data and metadata into your explorer. Tests that have been deemed bad will be removed from the explorer. Tests that have been SmURFed are updated. Tests that have been modified by you but not yet exported will show a warning saying that differences exist. Assuming you follow SmURF protocol and don't leave a test mid processing, this should not show up.
     - If you ever want to reset your "live" explorer data (i.e., you've made and saved many changes you don't want), click the "Clear Explorer Data"    button to remove your live folder. Reimport the data after that.

-

