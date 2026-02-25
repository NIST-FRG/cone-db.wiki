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
- Beginning of Day: In Git Bash, fetch/merge the up-to-date version of the NIST-FRG/cone-db repo to your computer
- To access the data explorer, <ins>Navigate the terminal to /cone-db/scripts/Cone_Explorer</ins> and run:
```
python -m streamlit run Cone_Main.py
```
- Navigate to the **SmURF Editor** page on the sidebar of the streamlit website and click `Import Data` to pull a copy of the updated repository data to your local explorer.
- SmURF files: correct metadata, adjust data, link to reports, generate material ID, note as a bad test. Save your edits in the explorer throughout the day. When modifications to a test are complete, click `Export Data and Metadata` in the sidebar to export to the Prepared-Final stage.
- End of Day: Wrap up SmURFing any tests that are still being done. Do NOT leave a test midway through review overnight, as this will lead to potential merge conflicts. Instead, finish and export test or revert it to Parsed. 
- Push your edited files up to the GitHub website. In the comments of your pull request, write a summary of what you have done for record keeping. For example, if you delete a file, write "Test #### deleted because *reason*." If a file is SmURFed successfully, write "Test #### connected to x report, SmURF to file *filename*".
- Merge the pull request for other users to pull in the next day
- More detailed instructions on how to use the SmURF Editor and data explorer as a whole are located in the [Explorer README](https://github.com/NIST-FRG/cone-db/blob/main/scripts/Cone_Explorer/README.md)
