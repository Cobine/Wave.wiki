# Wave download and setup

There are several options for using wave

## Executable

The quickest way to start using Wave is to download the executable file for the Wave Python Library. [Executable](Executable)

## Command Line

### PyCharm

An alternative to [PyCharm](PyCharm)

### Terminal

- [Wave download and setup](#wave-download-and-setup)
  * [1. Downloading the .exe file](#1-downloading-the-exe-file)
  * [2. Downloading Wave from Github (for Python install)](#2-downloading-wave-from-github--for-python-install-)
  * [3. Pycharm install for Wave](#3-pycharm-install-for-wave)
  * [4. Windows Command Line install for Wave](#4-windows-command-line-install-for-wave)
  * [5. Mac OS Command Line install for Wave](#5-mac-os-command-line-install-for-wave)
  * [Running Wave from the command line](#running-wave-from-the-command-line)

***

## 1. Downloading the .exe file
This section will move through downloading and running the .exe file for wave

***

## 2. Downloading Wave from Github (for Python install)
This set up is to be used if the .exe file will not install correctly. If the .exe file is available and can be run please use that.
Please note Python will already need to be installed on your machine in order to run through the install steps in these instructions.

**2.1 If you do not already have a study folder for the processing one will need creating.**
- This should be at a level which you have permissions to work from.

**2.2 Download Wave as a zip file:**
- **Navigate to the Wave repository which is [here](https://drive.google.com/drive/folders/12FcOPGjtMrf67V2BTQ_n3jf6SBh_jD8e):** 
- Right click on the folder name (pyqt-qui-template-master) & Click Download
- This might automatically download into your Downloads folder if no location is asked for.

**2.3 Place the downloaded zip folder into the study folder & Extract here.**
- When extracting the zip make sure to move up a level rather than leaving anything too hidden within folders. 
- Ideally this will leave all wave files within one folder in the study folder. 

** At this point wave is ready to be set up using the command line. There are two sets of instructions below.**
1. pycharm install [click here](https://github.com/Cobine/Wave/wiki/Setup/_edit#3-pycharm-install-for-wave)
- This software makes it simple to create a virtual environment and navigate through the folders
2. Widows Command line [click here](https://github.com/Cobine/Wave/wiki/Setup/_edit#4-windows-command-line-install-for-wave)
- If no access to pycharm, the similar code can be used to within windows command line.

***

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

## 4. Windows Command Line install for Wave

**4.1 Navigate to the study folder that has the Wave program folder in**

![4.1_WndwCmdLine](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/4.1_WndwCmdLine.png)

**4.2 Type cmd into the address bar and press enter**
- This will open a cmd line at the study level folder (to save a lot of navigation)

![4.2_WndwCmdLine_cmd](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/4.2_WndwCmdLine_cmd.png)

**4.3 Create a python virtual environment**
- In the command window type in **python -m venv env** and press enter

```python
python -m venv env
```

**4.4 Activate the virtual environment**
- Change directory to the newly created environment folder (env)  

```
cd env
```

- Once in type Scripts\activate to activate the virtual environment

```
Scripts\activate
```

![4.3_VirtEnvironment](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/4.3_VirtEnvironment.png)

- Once activated **(env)** will appear before the folder path in the window

![4.4_EnvWord](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/4.4_EnvWord.png)

**4.5 Change directory to the downloaded Wave folder in the main study directory**
- With the virtual environment being in the main study folder to change up a level and into the given Wave downloaded named folder type **cd ..\"_name of wave folder_"** and press enter

```
cd ..\WaveExtract
```

**4.6 Install all the python packages to the virtual environment**
- All packages needed are detailed in the requirements 
- Type pip install –r requirements.txt

```python
pip install –r requirements.txt
```

-This should take between 20-30 minutes to install the all the packages needed

![4.6_requirementstxt](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/4.6_requirementstxt.png)

**At this point everything that needs installing has been installed and should not need to be run again.**

Move on to (link) for opening Wave.

**4.7 once finished in the running Wave in the virtual environment navigate back to the environment folder and type **Scripts\deactivate** and press enter.**
- env will then disappear from the beginning of the folder path

```
cd ..\env
Scripts\deactivate
```

![deactivate virtual env](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/4.7_deactivate_env.png)

---

## 5. Mac OS Command Line install for Wave

**5.1 Navigate to the study folder that has the Wave program folder in**

**_cmd folder change screenshot_**

**5.2 Open up a new terminal at the folder level**
- Select the project folder, right click on it and go to services
- within services, click "New Terminal at Folder" to open a new terminal window
- This will open a a new terminal at the study level folder (to save a lot of navigation)

_**STUDY LEVEL FOLDER SCREENSHOT**_

**5.3 Create a python virtual environment**
- In the terminal type **python -m venv env** and press enter

```python
python -m venv env
```

**5.4 Activate the virtual environment**
- Change directory to the newly created environment folder (env)  

```
cd env
```

- Once in type bin/activate to activate the virtual environment

```
bin/activate
```

_**ENVIRONMENT SCREENSHOT**_

- Once activated **(env)** will appear before the folder path in the window

_**ENVIRONMENT SCREENSHOT**_

**5.5 Change directory to the downloaded Wave folder in the main study directory**
- With the virtual environment being in the main study folder to change up a level and into the given Wave downloaded named folder type **cd ../"_name of wave folder_"** and press enter

```
cd ../WaveExtract
```

**5.6 Install all the python packages to the virtual environment**
- All packages needed are detailed in the requirements 
- Type pip install –r requirements.txt

```python
pip install –r requirements.txt
```

-This should take between 20-30 minutes to install the all the packages needed

_**REQUIREMENTS SCREENSHOT**_

**At this point everything that needs installing has been installed and should not need to be run again.**

Move on to (link) for opening Wave.

**5.7 once finished in the running Wave in the virtual environment navigate back to the environment folder and type **bin/deactivate** and press enter.** 
- env will then disappear from the beginning of the folder path

```
cd ../env
Scripts/deactivate
```

**_deactivate screenshot_**

---
 
## Running Wave from the command line
The instructions below should work if using either Pycharm or Windows Command Line.

**1. As long as everything has been installed, change directory (cd) to the location of the run.py file**
- If just finished set up, this should be the same folder that you are already in as the run.py file is in the same folder as the requirements.txt

**2. In the terminal type _python run.py_ and press enter**

```python
python run.py
```

![RunWave](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/RunWave_2.png)

**3. From this point, after 1-2 minutes, wave should open.**

**4. See [General User Guide: Basics](https://gitlab.mrc-epid.cam.ac.uk/PATT/development/wap/-/wikis/Basics) on how to run wave.**

![WaveHomeScreen](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/RunWave_4.png)


