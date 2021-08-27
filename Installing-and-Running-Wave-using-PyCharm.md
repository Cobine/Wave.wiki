## Required Software
In order to install wave (wave pycharm) the computer will need both Python and Pycharm (community - free edition) already installed. If they are not installed, please click the links below install them. Make sure to to install the correct version for your operating system. 
- [Python](https://www.python.org/downloads)
- [Pycharm - Community edtion](https://www.jetbrains.com/pycharm/download/#section=windows)


## Installing pycharm

## 3. Pycharm install for Wave
This is the chosen software within the MRC Epidemiology unit used for command line work. If you do not have access to this you can follow the Windows command line instructions. Click [Here](https://github.com/Cobine/Wave/wiki/Setup#4-windows-command-line-install-for-wave) to go to section 4.

**3.1. Open pycharm**

**3.2 Create new project and give it the folder path to the top level folder where Wave as extracted to.** 

![Creating new environment image](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/3.1_PycharmProject.png)

**3.3 Create a new environment**
- Following the screenshot below all settings should be correct
- This will inherit the location of the main folder
- Make sure to create a new virtual environment (so all packages can be set to the requirements.txt file settings)
- Leave python version as default 
- Untick create a main.py

![Pycharm settings](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/3.3_PycharmProjectSettings.png)

**3.4 Once done click Create > Create from existing sources > This window**
- This will take a few minutes for all to be set up to complete

![Pycharm existing settings](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/3.4_PycharmExistingSource.png)

**3.5 The Pycharm project should now be made and complete**

**3.6 Click Terminal (button left hand corner). This will open the project folder which has just been specified.**

![Pycharm New Terminal](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/3.6_Pycharm_NewTerminal.png)

**3.7 Change to the area the requirement file has been saved (cd “folder”).**
- If the Wave folder has been saved in the main project folder it could be typed as "cd _wave folder_".

```python
cd wave_folder
```
- Once typed in press enter

![Wave Folder](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/3.7_Cd_WaveFolder.png)

**3.8 Type pip install –r requirements.txt**

```python
pip install -r requirements.txt
```

- This could take up to 20-30 minutes depending on your own PC
- The requirements file contains every package (including pampro) to be able to run Wave correctly. This is why the install can take a while to complete.

![Requirements.txt](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/3.8_RequirementsTxt.png)

**At this point everything that needs installing has been installed and should not need to be run again.**
Move on to (link) for opening Wave.
***