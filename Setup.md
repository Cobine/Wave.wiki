# Pycharm Wave Set Up

[[_TOC_]]

##1. Downloading the .exe file

This section will move through downloading and running the .exe file for wave



##2. Installing Wave to a Virtual Environment:
This set up is to be used if the .exe file will not install correctly. If the .exe file is available and can be run please use that.

**2.1. If not already, create a folder for the processing to be set up in. This can be anywhere that you can access.**
- This should be at a level which you have permissions to work from.

**2.2. Download Wave as a zip file:**
- **Wave:** https://drive.google.com/drive/folders/12FcOPGjtMrf67V2BTQ_n3jf6SBh_jD8e
- Right click on the folder name (pyqt-qui-template-master) & Click Download

**2.3. If not already, place the downloaded zip folder into the study folder.**

**4. Extract the zipped Wave folder here**
- Make sure to move up a level rather than leaving anything too within folders. 
- This should leave one folder for Wave inside the study folder. When entering the Wave folder you would see the components of wave. 

**5. Open pycharm**
- This is the chosen software within the MRC Epidemiology unit used for command line work. If your department/team use a different software the following instructions might need adapting.

**6. Create new project and give it the folder path to the top level folder where Wave as extracted to.** 
![1_PycharmProject](uploads/fcd366d074b8a1204606b2d46e9ce1b6/1_PycharmProject.png)

**7. Create a new environment**
- Following the screenshot below all settings should be correct
- This will inherit the location of the main folder
- Make sure to create a new virtual environment (so all packages can be set to the requirements.txt file settings)
- Leave python version as default 
- Untick create a main.py

![2_PycharmProjectSettings](uploads/f374131c8bcfcebceb79694a97019940/2_PycharmProjectSettings.png)

**8. Once done click Create > Create from existing sources > This window**
- This will take a few minutes for all to be set up to complete
![3_PycharmExistingSource](uploads/8afec82054e37513563189400beb6cdb/3_PycharmExistingSource.png)

**9. The project should now be completed being made**

**10. Click Terminal (button left hand corner). This will open the project folder which has just been specified.**
![4_Pycharm_NewTerminal](uploads/80d2aa524d46d860e5a3178895af9c9b/4_Pycharm_NewTerminal.png)

**11. Change to the area the requirement file has been saved (cd “folder”).**
- If the Wave folder has been saved in the main project folder it could be typed as "cd <wave folder>".
- Once typed in in press enter

![5_Cd_WaveFolder](uploads/9a249d582cca4769e9891b7723f42367/5_Cd_WaveFolder.png)

**12. Type pip install –r requiquirements.txt**
- This could take up to 20-30 minutes depending on your own PC
- The requirements file contains every package (including pampro) to be able to run Wave correctly. This is why the install can take a while to complete.

![6_RequirementsTxt](uploads/1bda10f7f079862deafb2e980cf4dbc6/6_RequirementsTxt.png)

**At this point everything that needs installing has been installed and steps 1-12 should not need to be run again.**
 
## Running Wave from the command line
**1. As long as everything has been installed, change directory (cd) to the location of the run.py file**
- If just finished set up, this should be the same folder that you are already in as the run.py file is in the same folder as the requirements.txt

**2. In the terminal type run.py and press enter**
![8_RunWave](uploads/1a87781449b3247b6560be2f0c2e44fe/8_RunWave.png)

**3. From this point, after 1-2 minutes, wave should open.**

**4. See [General User Guide: Basics](https://gitlab.mrc-epid.cam.ac.uk/PATT/development/wap/-/wikis/Basics) on how to run wave.**
![9_WaveHomeScreen](uploads/84d6dd765ef6897ff46cd91687ea46d9/9_WaveHomeScreen.png)

