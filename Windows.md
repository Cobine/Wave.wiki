The Windows Command Line is to only be used if you cannot run the exe or use PyCharm to install wave. If you need to try the exe file first, please [Click here](https://github.com/Cobine/Wave/wiki/Executable) to navigate to instructions on running the exe.

**If you are comfortable using windows command line for the install please continue.**

***

## Required Software
In order to install wave the computer will need Python already installed. If it is not installed, please click the link below install Python. Make sure to to install the correct version for your operating system. 
- [Python](https://www.python.org/downloads)

***

## Downloading Wave
- Navigate to the Wave main page on Github [Click Here](https://github.com/Cobine/Wave)
- Click "Code" and the "Download Zip"
    * This should download Wave to your downloads folder
- move the zip file to the main study folder
- unzip the folder leaving it called "Wave-main"
   * Make sure when unzipping it does not leave a further "wave-main" folder as a sub folder (as the rest of the instructions to be followed for just one level of subfolders)

***

## Windows Command Line install for Wave

- Within Windows navigate to the study folder containing the previous download

![4.1_WndwCmdLine](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/4.1_WndwCmdLine.png)

- Type cmd into the address bar and press enter
    * This will open a command line at the study level folder

![4.2_WndwCmdLine_cmd](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/4.2_WndwCmdLine_cmd.png)

- Type **python -m venv env** and press enter to create a python virtual environment

```python
python -m venv env
```

- Change directory to the newly created environment folder (env)  

```python
cd env
```

- Once in type Scripts\activate to activate the virtual environment
    * **(env)** will appear before the folder path in the window once activated

```python
Scripts\activate
```

![4.3_VirtEnvironment](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/4.3_VirtEnvironment.png)


![4.4_EnvWord](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/4.4_EnvWord.png)

- Change directory to the downloaded Wave-main folder
    * As this has been placed within the main study folder (where the virtual environment has been set up), type **cd ..\wave-main\Wave_software"**
    * Press enter

```
cd ..\wave-main\Wave_software
```

- Install all the python packages to the virtual environment by typing **pip install –r requirements.txt**
   * All packages needed are detailed in the requirements text file which was downloaded in the wave zip
   * This should take up to 20-30 minutes to install the all the packages needed

```python
pip install –r requirements.txt
```

![4.6_requirementstxt](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/4.6_requirementstxt.png)

**At this point everything that needs installing has been installed and should not need to be run again.**

## Deactivating the virtual environment

- Once finished in the running Wave in the command line type **Scripts\deactivate** and press enter.
   * env will then disappear from the beginning of the folder path

```python
cd ..\env
Scripts\deactivate
```

![deactivate virtual env](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/4.7_deactivate_env.png)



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
 
