### Overview
The Cone Calorimeter was developed in 1982 as a mechanism to calculate the heat released by a burning material through oxygen consumption calorimetry. The Cone has since become ubiquitous in the field of Fire Protection Engineering, with thousands of tests being performed by dozens of institutions in the subsequent decades. The purpose of the SmURF process is to incorporate these years of data into a centralized repository. Raw test data will be parsed into a uniform format, repaired when necessary, and linked to the publication it was collected for. Key features and statistics of the data will also be calculated.


### Getting Started
0. Create a Github User Account [5 min]
1. [Install Git Bash; Fork and clone the cone-db repo](https://github.com/NIST-FRG/cone-db/wiki/Git-Notes-Getting-Started) [10 min]
2. [Install Python 3.12](https://www.python.org/downloads/release/python-31210/) [5 min]
3. Follow [these instructions](https://github.com/NIST-FRG/cone-db/wiki/VS-Code---Python-Setup) to install and set up VS Code [10 min]
4. Install a LaTeX editor, like [TeXstudio](https://www.texstudio.org/), that will allow you to contribute to (write, edit, and compile) technical documents related to this project. New to Git/LaTeX? Try compiling ..\DOCUMENTS\Wood_Report\TN_Wood.tex [5 min]

### Role of SmURF in Data Processing
The cone database repository consists of two stages of data for each test: **Parsed** and **Prepared-Final**
- **Parsed** data is pulled directly from the legacy/external data files. Naming conventions are inconsistent.
- During the SmURF process, **Parsed** files are reviewed, modified, and renamed for export to the **Prepared-Final** stage, where they can be incorporated into the greater Material Flammability Database.
- For a more detailed description of the data processing workflow, see the [Scripts README](https://github.com/NIST-FRG/cone-db/blob/main/scripts/README.md)

### Daily Workflow
The daily workflow for SmURFing is as follows:
- Beginning of Day: In git bash (or terminal on Mac), cd into the cone-db directory, and pull in any upstream changes using the following command. Any changes to the scripts or files SmURFed by others will be brought into your local repo. For safety, immediately push these changes to your online fork.
```
git pull upstream main
git push origin main
```
- Note that if you have an existing version of a parsed metadata file that someone else SmURFed and committed to the repo, you may receive an error saying that your changes to those files will be overwritten, and that the pull was aborted. In that case, simply delete those files, and you will be able to pull in the up-to-date versions.
- Enter the cone-db directory in your VS code terminal. Your virtual environment (refer to the [VS Code Python Setup](https://github.com/NIST-FRG/cone-db/wiki/VS-Code---Python-Setup) page of the wiki) should activate automatically. You will know it is active if a green "(venv)" shows up next to your command line in the terminal. If it does not, run the following command. Replace *path_to_your_conedb* with the rest of the file path.
```
& *path_to_your_conedb>*\cone-db\venv\Scripts\Activate.ps1  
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

- Queueing files to SmURF: The main way we will process files is by first finding a NIST publication/report using the Cone Calorimeter, then finding tests that were performed for it.
     - Go to the metadata search page of the explorer website. Change the SmURF status (the dropdown bar at the top of the page) to not SmURFed.
     - In the search bar, using the report you are working on, look up key words to find tests from that report. These could be unique material names/codes, test dates (should be before publication date, within a few years), conditions, comments, etc... There is now exact science to this so it may take a little practice. Tests with similar test numbers can typically be assumed to go together.
     - For each test you find that corresponds to your report, click the "Add to Queue" checkbox in the metadata search table. 
     - To make the search simpler, toggle the `View Critical Metadata Only` switch to reduce the number of columns to look through. The table will display File name, Add to Queue, Material Name, Test Date, Heat Flux (kW/m2), Orientation, and Comments. The search function will still look through all 
     - Once you have queued your tests, re-enter the SmURF editor tab, and click the "Show only queued tests" checkbox in the sidebar to only work with those tests

- SmURFing a file: Files are to be processed one at a time in order to correct/fill out their data and metadata as needed. Further details on these steps and how to use the SmURF Editor are available in the [Cone Explorer README](https://github.com/NIST-FRG/cone-db/blob/main/scripts/Cone_Explorer/README.md) and as notes at the bottom of the Editor page.
     - Open up to a test you are ready to SmURF either from your Queue or via the search bar at the top of the page
     - First, review the data available. Specifically, look at HRR and Mass (or HRRPUA/MassPUA if the base signals are not available). Only clip/modify data that is obviously incorrect. For example, if there is a single point spike, if mass starts at zero and shoots up, etc... Be incredibly conservative in this step. If you are not sure, do nothing.
     - Next, review the metadata. In general, make sure there are no typos, every attribute is with the right key (ex. the date will sometimes pop up in the material name field). Following this, try to fill in as many metadata fields as you can. The relative importance of each item is listed in the [Metadata Cheat Sheet](https://github.com/NIST-FRG/cone-db/wiki/Metadata-Cheat-Sheet). When filling out metadata, look at the comments item and through the report itself to find the correct information.
     - When inputting metadata, be sure to click the "Save Metadata" button occasionally, especially if you are going to change tabs or close out in the middle of processing a test. This will ensure changes you have made remain.
     - When you have finished processing a test, make sure you have given it a material ID that links to the publication/report and that all changes are saved. Click the "Export Data and Metadata" button to move the test from your explorer to the prepared-final stage of processing. A csv data file containing your edited data and a json metadata file containing your updated metadata are created, both with the naming convention *materialID*_*heatflux*_*vert/hor*_[*optional-parameters*]_R*replicate#*.The optional parameters are not essential for the generation of a test name, but they will be populated whenever the relevant parameters exist in the metadata. The optional parameters are formatted as *thickness-ignition-frame-grid*, with only those present being populated. See the [Metadata Cheat Sheet](https://github.com/NIST-FRG/cone-db/wiki/Metadata-Cheat-Sheet) for more information. The parsed metadata file is also updated so its contents match that of the prepared version, but it keeps the original file name.

- Sending files to the upstream repository: You have now SmURFed several tests, and they have been prepared in your local clone of the repo. You now must send them upstream so everyone will have your changes.
     - For each test you modify, there are three files which must be version controlled: the prepared final csv data file and both the parsed and prepared final versions of the metadata. Relative to the cone-db directory, these tests can be found in the following locations, where *original source* refers to the value of the metadata item "Original Source."
          - Prepared Data: Exp-Data_Prepared-Final/*original source*/*newfilename*.csv
          - Prepared Metadata: Metadata/Prepared-Final/*original source*/*newfilename*.json
          - Parsed Metadata: Metadata/Parsed/*original source*/*oldfilename*.json    
     - For example, the test 18110048 was SmURFed to RedCedar_50kW_vert_R1. The tests were performed on the white FTT cone in 2018. The three files that were pushed to GitHub were:
          - Prepared Data: Exp-Data_Prepared-Final/FTT-White/2018/RedCedar_50kW_vert_R1.csv
          - Prepared Metadata: Metadata/Prepared-Final/FTT-White/2018/RedCedar_50kW_vert_R1.json
          - Parsed Metadata: Metadata/Parsed/FTT-White/2018/18110048.json   

     - To push these files, cd into the cone-db directory in git bash (or terminal on Mac). For each file you want to push, you must run the command

     ```
     git add path/to/file
     ```
- Once all files have been added, (you can check this by running the `git status` command- see the section of [Git Notes](https://github.com/NIST-FRG/cone-db/wiki/Git-Notes-Getting-Started) on updating the central repo for detailed instructions on this), run the following commands to create your commit and push it to the online version of your fork.

     ```
     git commit -m "*Message about the commit*"
     git push origin main
     ```
- Go to your fork page on the GitHub website. You will see a message saying, "This branch is 1 commit ahead of NIST-FRG/cone-db:main." Click the word commit, which should be a hyperlink.
- You will be brought to a page where you can see what changes were made. Review them to ensure they are correct, then click the green "Create Pull Request."
- Add a description of what changes were made and click "Create pull request" again. This request will be merged into the central repo by an admin if performed correctly.
- If your pull request is denied (i.e., there was an error in your work), you will need to revert the commit(s) locally and try again. To do this, in git bash enter the command

```
git reset HEAD~#
```
- where # is the number of commits within your pull request. This will revert those commits and unadd all of the files from your staging area. All of the changes you made to the files will still exist. You can then make the necessary corrections and redo your commit and pull request. Note also that when you reset, you will need to force push the changes to your origin:

```
git push origin main -f
```


- To re-SmURF a file, you can add it to the Queue in metadata search in 2 ways. One is to set the status to SmURFed and find the new file name you created. Do this for minor changes where the file name will remain the same. The other is to set the status to All (Parsed Versions) and queue the original testname. This can be done in all cases. In both cases, the parsed version of the file located within your explorer will be added to the Queue to be modified.

### Additional SmURF Tasks
Llama Parse:
A large portion of the legacy data to be processed was stored in physical files. These files have been scanned to pdfs, but must be further processed to become machine readable. 
1. The pdf files will be located on the shared google drive "Llama Time", locate and download the pdfs you would like to process.
2. Go to the [LlamaParse Website](https://www.llamaindex.ai/llamaparse), click "try for free" to create a free account or login.
3. Once logged in, go to the "Parse" page on the left side bar, and drop one pdf into the drag and drop window.
3. Under "Configuration", select "Agentic Plus 45 cr". Then, click "Advanced Settings"
4. Under "Advanced Settings", toggle "Enable Cost Optimizer" and "Output tables as markdown".
5. Click "Run Parse" at the bottom right of the screnn, and download the output as a .md file when complete.


Preparsing Files:
After llama parsing, we will need to preparse markdown files into data csv and metadata json files. The steps are as follows
1. Initially llamaparse a pdf into a markdown files; drop that markdown file into the ReLlamma 2026 subfolder within the Llama Time Drive.
2. Download the markdown files, and drop them into the folder  ..cone-db/data/raw/Box/Unsorted_new
3. Run the script DetectFormat_Cone.py; this will seperate the markdowns into folders based on type: md_A_new, md_B_new, and md_C_new.
4. Before running the preparsing script, scan through each markdown file. Make sure that a) the test numbers are continuous, b) the data is continuous, c) the column headers do not have typos, d) the table format is consitently pipe (|) delimited. Make corrections as needed, this may include rellamaing certain pages of the pdf that were incorrect or did not get placed in the markdowm.
5. Once the markdown files look correct, run the relevant preparse script (Preparse_Cone-mdA_2.py, Preparse_Cone-mdB_2.py, Preparse_Cone-mdC_2.py). If all markdown files are formatted correctly, they should preparse. The printout will show you if something did not preparse properly. Normally this will be a test number error or a similar formatting issue.
6. Spot check the output data and metadata files for each test (..cone-db/data/preparsed/Box/md_A,B,orC) to make sure they are correct and complete.
7. When you believe your fresh prepased files are correct, copy them into the elwood drive (\\elwood\733\internal\Material-Flam-DB\Cone\Box-PreParsed\md_A,B,orC). If an older version of that file exists, overwrite it.

Generating Material Metadata:
As part of SmURFing, you have generated several Material IDs for test samples found in legacy reports. While the individual test metadata contains some material information, we need to generate a Material Metadata file containing a full material description and averaged test parameters.
1. Make a copy of the file Material_Metadata_Template.json within ...cone-db/Metadata/Materials
2. Change the name of this copy to the *Material ID*.
3. Fill out the metadata fields as completely as possible 
{
    *"Common Names": "BMI-Graphite Fibers Panels",
    "Material ID": "Composite-BMIResin-NBSIR883733",
    "CAS Number": null,
    "Trade Name": null,
    "Model Number": null,
    "Manufacturer": null,
    "Country of Origin": null,
    "Distributor / Harvesting Site": null,
    "Date Acquired": null,
    "Description": {
        "Color": null,
        "Shape": null,
        "Finish": null,
        "Form": null,
        "Thickness": null,
        "Notes": "Bismaleimide (BMI) epoxy panel with graphite fiber reinforcement"
    },
    "Categories": {
        "NFIRS": null,
        "Synthetic/ Natural/ Vegetation": "Synthetic",
        "Copolymer/ Homopolymer/ Composite": "Composite",
        "Thermoset/ Thermoplastic": null,
        "Composite Layers": null,
        "Additives": {
            "Plasticizers": {
                "Name": null,
                "Weight %": null
            },
            "Stabilizer": {
                "Name": null,
                "Weight %": null
            },
            "Flame Retardant": {
                "Name": null,
                "Weight %": null
            },
            "Colorant": {
                "Name": null,
                "Weight %": null
            },
            "UV Stabilizer": {
                "Name": null,
                "Weight %": null
            }
        }
    },
    "Molecular Weight": null
}