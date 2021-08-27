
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