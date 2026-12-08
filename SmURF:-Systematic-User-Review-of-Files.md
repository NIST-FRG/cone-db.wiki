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

### Generating Data to SmURF
**Llama Parse**:
A large portion of the legacy data to be processed was stored in physical files. These files have been scanned to pdfs, but must be further processed to become machine readable. 
1. The pdf files will be located on the shared google drive "Llama Time", locate and download the pdfs you would like to process. Specifically, pdfs needing to be converted to markdown are located in "Llama Time / Scanned Files / ReLlama 2026 / PDFs to ReLlama".
2. Go to the [LlamaParse Website](https://www.llamaindex.ai/llamaparse), click "try for free" to create a free account or login.
3. Once logged in, go to the "Parse" page on the left side bar, and drop one pdf into the drag and drop window.
3. Under "Configuration", select "Agentic 10 cr". Then, click "Advanced Settings"
4. Under "Advanced Settings", toggle "Enable Cost Optimizer" and "Output tables as markdown".
5. Click "Run Parse" at the bottom right of the screen, and download the output as a .md file when complete.
6. If the output markdown has nonsensical characters, try using the 45 credit option without the cost optimizer. 
7. When you have successfully generated a markdown file, move the pdf into the "Already Llama'd" subfolder of "PDFs to ReLlama"


**Preparsing Files**:
After llama parsing, we will need to seperate the tests in each markdown file into individual data csv and metadata json files. The steps are as follows
1. Initially llamaparse a pdf into a markdown files; drop that markdown file into the google drive folder "Llama Time/ReLlama 2026/ Markdowns to Preparse".
2. Download the markdown files, and drop them into the folder  ..cone-db/data/raw/Box/Unsorted_new
3. Run the script DetectFormat_Cone.py; this will separate the markdowns into folders based on type: md_A_new, md_B_new, and md_C_new. After sorting, select a format to preparse, and delete all except a few (~5 files) to avoid missing errors (the files will still exist in 'Unsorted_new' to be re-sorted).
4. Before running the preparsing script, scan through each markdown file you wish to process. Make sure that a) the test numbers are continuous, b) the data is continuous, c) the column headers do not have typos, d) the table format is consistently pipe (|) delimited. Make corrections as needed, this may include rellamaing certain pages of the pdf that were incorrect or did not get placed in the markdown.
5. Once the markdown files look correct, run the relevant preparse script (Preparse_Cone-mdA_2.py, Preparse_Cone-mdB_2.py, Preparse_Cone-mdC_2.py). If all markdown files are formatted correctly, they should preparse. The printout will show you if something did not preparse properly. Normally this will be a test number error or a similar formatting issue.
6. Spot check the output data and metadata files for each test (..cone-db/data/preparsed/Box/md_A,B,orC) to make sure they are correct and complete.
7. (On-Site SmURFs) When you believe your fresh preparsed files are correct, copy them into the elwood drive (\\elwood\733\internal\Material-Flam-DB\Cone\Box-PreParsed\md_A,B,orC). If an older version of that file exists, overwrite it.
8. (Remote SmURFs) When you believe your fresh preparsed files are correct, copy them to the Llamatime google drive (Llama Time / All Preparse Data / Box / md_A,B,orC). Because multiple SmURFs will be active, be sure to regularly pull down new preparsed data to your local directory (..cone-db/data/preparsed/Box/md_A,B,orC). This ensures data will not be continuously preparsed and that everyone has all the preparsed data to parse.
9. When a markdown file has been preparsed, move it to the subfolder "Already Preparsed" within  "ReLlama 2026"

*Note*: Adminstrators will regularly move preparsed data between the Llamatime Google Drive and elwood shared drive to ensure both locations contain all preparsed data.

**Parsing Files**:
Preparsed data and metadata are converted to a standardized format and pulled into the Parsed stage of your local Repository. These scripts also generate parsed data csvs, which are not version controlled.

- On-Site SmURFs: Run the parsing scripts Parse_Cone-mdA,B,orC.py and Parse_Cone-Babrauskas.py to parse the data on the elwood server.
- Remote SmURFs: Run the parsing scripts Parse_Cone-local-mdA,B,orC.py and Parse_Cone-local-Babrauskas.py to parse data from (..cone-db/data/preparsed/Box/md_A,B,orC). This process requires you regularly download preparsed data from the Llama Time google drive to stay up to date.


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
     - **Open Test file.** Open a test that you are ready to SmURF, either from your Queue or via the search bar at the top of the page.
     - **Review test data.** Specifically, look at HRR and Mass (or HRRPUA/MassPUA if the base signals are not available). Only clip/modify data that is obviously incorrect. For example, if there is a single point spike, if mass starts at zero and shoots up, etc... Be incredibly conservative in this step. If you are not sure, do nothing. The one exception is that time resolved mass data must be tared if it exists. View 'Mass (g)' in the data viewer for the taring options to pop up in the sidebar. Select the mass you would like to tare to (the mass of the sample) and the time you would like to apply the tare to (defaults to the first valid mass reading, 9/10 times this is correct, only change this if the initial mass data is incorrect). If manual taring is not performed, automatic taring will be performed upon export, using the first numeric mass value in the dataset.
     - **Review metadata.** In general, make sure there are no typos, every attribute is with the right key (ex. the date will sometimes pop up in the material name field). Following this, try to fill in as many metadata fields as you can. The relative importance of each item is listed in the [Metadata Cheat Sheet](https://github.com/NIST-FRG/cone-db/wiki/Metadata-Cheat-Sheet). When filling out metadata, look at the comments item and through the report itself to find the correct information.
     - **'Save' metadata continuously.** When inputting test metadata, be sure to click the "Save Metadata" button occasionally, especially if you are going to change tabs or close out in the middle of processing a test. This will ensure changes you have made remain.
     - **Define Matl-ID.** When you have finished processing a test, make sure you have given it a material ID that links to the publication/report and that all changes are saved. Click the "Export Data and Metadata" button to move the test from your explorer to the prepared-final stage of processing. A csv data file containing your edited data and a json metadata file containing your updated metadata are created, both with the naming convention *materialID*_*heatflux*_*vert/hor*_[*optional-parameters*]_R*replicate#*.The optional parameters are not essential for the generation of a test name, but they will be populated whenever the relevant parameters exist in the metadata. The optional parameters are formatted as *thickness-ignition-frame-grid*, with only those present being populated. See the [Metadata Cheat Sheet](https://github.com/NIST-FRG/cone-db/wiki/Metadata-Cheat-Sheet) for more information. The parsed metadata file is also updated so its contents match that of the prepared version, but it keeps the original file name.

- Generating Material Metadata:
As part of SmURFing, you have generated several Material IDs for test samples found in legacy reports. While the individual test metadata contains some material information, we need to generate a Material Metadata file containing a full material description and averaged test parameters.
     - Make a copy of the file Material_Metadata_Template.json within ...cone-db/Metadata/Materials
     - Change the name of this copy to the *Material ID*.
     - Fill out the metadata fields as completely as possible. Please refer to the [Metadata Cheat Sheet](https://github.com/NIST-FRG/cone-db/wiki/Metadata-Cheat-Sheet) for specifics, as you did for test metadata.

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



### SmURF File Processing Flow Chart

[![](https://mermaid.ink/img/pako:eNqtWc1u20YQfpUFc2gCWDYlWYwkFAn06wSJI8OSU7RWUdDi2iJMkcJqFduVfem5QAv00GNvfYa-VfsIndk_ruSlHf_4IO7uzHw7MzszO6RX3iSLqNf0TpPsYjINGSej7piNUwJ_Qw7zl8fi8eMrUiq9IZ0pnZwPsyWb0JV8vL3R7Pq5WJ6csXA-Jf2Y0W7Iw-Ox999ff_7y7z-_kf77wx7ptkatsfej5sc_Cxf3uW5nl9cEfva7IAxPQva7hJzGCV3cI9kfja4J_HSGn0EUBsAy_OyWtcdiM2HjAaPzkC0oiOsh-GLC4jnfkDdkJdYP42Q1XE4mdLHI_aI4kSg0_JRdk_0wXYZJP76ETeSYgLsuAX9NhSKI7-nimnSy2Xyw5KuxB7_zJSckik9PKVu8HXtrmyvGXHKPpoAGW8OAspDT3JRo072WLCo-PI_nUhZHG8wSV1sAHrVcGO3A3OKnaVQYOJ0spd22CJs__iadwadeqdsmHwed1kdy2DsY3HGMBuNAbIoKiAEG8xndEBRuRbI8Xc1ccNqGO-pdxgu-WBlsQsXCpt-1S7QmlrddrtbuHsUzCtj4WPBwNickpReUudDfhYvh7OiwD-wwBL1x4mKEFDBKi3Qo1viQntG0nfEpaCzGmBt86lB2kCZXMs1wJDZxcImIUfnkiJncq6pU9C7nJRz-JFd3vj1hO29EHmdMpGkhwD4VAPiIAGDnKwGsSCyMJlAqyRhlIiZ__Z1MIEJLVC06FHo_m2cMA0oOYNsl51nq4GyHkeTRZwgLhKADXIcjD_Fj_AUjRE4IiYElgSWXQJcmfZbNUAK0gRnF-DuFJSnj0KibpdzoD5NvQP1YzB3MCGwiCyd3hZYO13WDC4MWD7ILJW2Vn2lhjZPJM79ShuKQEJ4VGvldyFKMRhWUhFzEfAq_sBynZwWGArMIrALM25n0JaYXIo1wIE_V5XBYHnwAK7vCwsEHl3FHi_AkwVOXA6f9STw5hyO2Drqvbj1Rk2FRWXFIZ9mX--IA4NA9-NjZz8DvVxpoGAoUfOilXhRzYYNbe0k2twg4hIrwkgOjoHDEfW7FWEC8YzsscAFCiU547EwzcESi6gMOCSkT0uKcxSdL7jJ-dDWnwp5eyhmE0iRjDMDdBTPJwkgYgwOpYOQ-anSZUgOHd_K2kgSyD4-8hQqfxjSJIF0iWHOpAUxCYcG8APCoKJSk05UaciJzpfBagvIny4EcFJSzrymk2A704zRMTGtAo5JYKL6hge3W3bAm-nV3BIjcuiEeBmMZeFf7shfzd8sTfVUcHQxHh73WPtl7P3p31L7dX81i3hbxI8fWDWCSK41g7SU6II2aggFIr27j7GWZDSQqqzhQDYMMOU5Of3WHXbKVI6VtbOvybkmTZa9dSDYoOUk2iFYntcaj1kytMB2UJSaco4RcdDzgQlDTPGOHpbn0XG6L_da1ua6cPIMkQh7TWGkmLWTVOtVPFejvotv6rwFK3Tf3NAs5j-m63DyomGrfCtRad5-4mZBRXt3rRNTWQdRP1QIhg2l2NM0s5JrnLY6bCVXPuw7Nk0vlSFbvU8CGWHm7o5lydMOkW4sCFrHdenezeXybZm4iOvjEi6LqgTSbnisG0Q7dBlvj6sqO6dr0PHk8SylxNLa4baUgqgbm9h0tZ7lV-m520NEa2btoopzlPlbti4MsPZbkqlv9hHNf2xGiNUDVdQ9gKpeaC6K88DVJzqwcxps9z1hxz7sgLTmZhuq-N59U1FwIqwte09TUbLqJbdMFuLjxLeqtBsuWzleciufiKgldmawaSKvWOyqt3AI5zN12NwPeSZs7qT5DfwuxC9MGyVZAkwrUU0BFe2u0-3SzyopkXU_4vJ64qDoHXTRTswuJTJHg-n55DD_5vW2aEH4FOSM-2eEnr6T5ouH3eg1_a8FZdk6bL6rVqhqXLuKIT5uV-eXWJIMX2eYL3_fXcWALhdLvt4NO-dEo2NI8CxAeyDMYZr6_Ga26r_1HYumTkUj1151er_04JF0BjVJBO3gklE7VpyOpF4Sn-0mVzecAMqXs6WCqZqiQqvfbjfrjgCx394Je0G89MgZ00XyGo8tr2DOkjF32niE-8yr59LwxRVXr1ao9KZlFDX6KWuuY-v8gCtK3dKu3d2vlDchqDtkXf5uHih_HHVi-HwSdzoOw1IuTwEoB12DtloNGr1xoqgtLfyJ1oFX8dqXVehCa-U7gMLRa6XSrlQfByVdyB1alUm9XKvc4zdvyzlgceU3OlnTLm1E2C3HqreQuY49PKbxLek2CXwjZ-dhDwg3IzcP0hyybaVGWLc-mXvM0TBYwW86jkNNuHJ6xMGeBV3DKOtky5V4T1GsIEK-58i5hHgTbu341KPvlerBbC8q1Le_Ka5bq9ca2H-zu1mrlRrncqO7ebHk_i32r29Wg4Qe-X67V6-XXtcqWR6Ehzti-_Mef-P_fzf8eLsDr?type=png)](https://mermaid.live/edit#pako:eNqtWc1u20YQfpUFc2gCWDYlWYwkFAn06wSJIsOSU7RWUdDiSiJMkcKKiu3KvvRcoAV66LG3PkPfqn2EzuwfV9LSjn98EHd3Zr6dmZ2ZHdJrZ5wE1Kk7kyi5HM98lpJhe8RGMYG_QQrzl2f88eMrUii8Ia0ZHV8MkhUb07V4vL1V7Oq5XJ1Pmb-YkW7IaNtP_bOR899ff_7y7z-_ke77kw5pN4aNkfOj4sc_Axf3uWkmVzcEfnptEIYnIb02IZMwost7JLvD4Q2Bn9bgM4jCAFgGn-2y5phvxm08ZnThsyUFcTUEX4xZuEi35DVZinX9MFoPVuMxXS4zv0hOJHINPyU3pOfHKz_qhlewiRgTcNcV4G-okAfxPV3ekFYyX_RX6XrkwO9ilRIShJMJZcu3I2djc8mYSR7RGNBgaxhQ5qc0MyXYdq8hi4oPLsKFkMXRFrPAVRaARw0XBgcwN_hpHOQGTiuJabvJw-aPv0mr_6lTaDfJx36r8ZGcdI77dxyjxjjmm6ICfIDBPKVbgtytSBanq5hzTltzB52rcJku1xqbUL6w7XflEqWJ4W2bq5W7h-GcAjY-lqk_XxAS00vKbOjv_OVgfnrSBXYYgt44sTFCCmileTrka3xCpzRuJukMNOZjzI10ZlG2H0fXIs1wxDexcPGIkflkiZnMq7JUdK4WBRz-JFYPvj1nB294HieMp2kuQI9yAHwEAHDwlQBGJOZGEygVJYwyHpO__k7GEKEFKhctCr2fLxKGASUGsO0qTZPYwtn0A8GjzhAWCEEH2A5HHOLH8AtGiJgQEgJLBEs2gTaNuiyZowRoAzOK8TeBJSFj0aidxKnWHybfgPohn1uYEVhHFk7uCi0VrpsG5wYtHmQbSto6O9PcGieSZ3EtDcUhIWmSa-R3PosxGmVQEnIZpjP4heUwnuYYCsw8sHIwdzPpS0gveRrhQJyqzeGw3P8AVra5hf0PNuNOl_55hKcuBlb7o3B8AUdsHHRX3nq8JsOitOKEzpMv98UBwKF78HHQS8Dv1wpo4HMUfKilThCm3Aa79oKsbxFwCOXhJQZaQe6I-9yKsYB4Z2ZY4AKEEh2noTXNwBGRrA84JKRISCNNWXi-Sm3GD68XlNvTiVMGoTROGANwe8GMEj_gxuBAKBjYjxpdJtXA4Z28jSiC7MMjb6DCk5BGAaRLAGs2NYCJK8yZlwAe5IWScLpUQ0xEruReS1D-RDkQg5xy9jWFFNuBbhj7kW4NaFDgC_k3NLDt3A0bol93R4DIzg3xMBjDwLval6Mwfbc6V1fF6fFgeNJp9MjR--G70-ZufzUP0yaPHzE2bgCdXHEAay_RAXFQ5wxAerWLc5QkJhCvrPxAFQwyZDgZ_dUddolWjhT2sa3LuiVFFr12LlmjZCTRIBqd1AaPXNO1QndQhhh3jhSy0fGAc0F184wdluJSc7Et9ls3-rqy8vSjAHl0Y6WYlJBR62Q_laO_jW7qvwEodN_eUy9kPLrrsvOgYrJ9y1Fr0338ZkJGcXVvElFbC1E9ZQuEDLrZUTS9kGmetTh2JlQ96zoUTyaVIRm9Tw4bYmXtjmLK0DWTai1yWPh2m93N9vFtm7mNaOHjL4qyB1Jsai4ZeDu0C7bB1RYd043uebJ4FlL8aExx00pOlA3M7h0tZplV6m620NEa0bsoophlPpbti4UsPBZlqhv9hHVf0xG8NUDVVQ-gK5ecc6K48BVJzIwcxps9y1h-z9sgDTmRhvK-159U5JwLywte0eRUb7qNbdI5OL_xDepOg2VKZytWxTNxmYS2TJYNpFHrLZVWbIEc-m67mwHvpO2dZJ-hvoWYhWmLZCqgSDnqSaC8vRXafboZZUWwbiZ8Vk9sVJWDNpqu2blEJklwfb88g5_s3tZNSHoNOcM_2eEnr6j-ouZ2OjV3b5my5ILWX5TLZTkuXIZBOquXFld74wReZOsvXNfdxIEtJEq32_RaxUejYEvzLEB4IM9gmP7-prVqv3YfiaVORiBVX7c6nebjkFQF1Ep5Te-RUCpVn44kXxCe7idZNp8DSJeyp4PJmiFDqtpt1qqPAzLc3fE6XrfxyBhQRfMZji6rYc-QMmbZe4b4zKrk0_NGF1WlV6PypGTmNfgpam1iqv-DSEjX0K3aPKwUtyDLGWSX_20fKn4ct2C5rue1Wg_Cki9OHCsGXI11WPRqnWKuqTYs9YnUglZym6VG40Fo-juBxdByqdUulx4EJ17JLVilUrVZKt3jNGfPmbIwcOopW9E9Z07Z3Mepsxa7jJx0RuFd0qkT_ELILkYOEm5BbuHHPyTJXImyZDWdOfWJHy1htloEfkrboT9lfsYCr-CUtZJVnDp1UK_KQZz62rmCueftH7plr-gWq95hxStW9pxrp16oVmv7rnd4WKkUa8VirXx4u-f8zPct75e9muu5brFSrRZfV0p7DoWGOGE98Y-_cRJPwqlz-z-hiMHF)