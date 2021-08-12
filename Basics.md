# User guide for Wave

- [User guide for Wave](#user-guide-for-wave)
    + [Opening the Software](#opening-the-software)
    + [Home Screen](#home-screen)
    + [Loading Files](#loading-files)
    + [Load Output folder](#load-output-folder)
    + [Selecting files](#selecting-files)
    + [Processing files](#processing-files)
    + [Configuration](#configuration)
    + [Settings](#settings)
    + [Data Dictionary](#data-dictionary)

---

### Opening the Software  
To run, open the exe.
  
  
### Home Screen
The home screen can be broken down into 3 sections:  
1. **Files:** section for loading files and setting the output folder  
2. **Configuration:** section to toggle between file types and edit the settings for the results  
3. **Processing:** section to display the loaded files, select files, submit the processing and display the status of processing files  

![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/1.0_WaveHomeScreen.png)
  
### Loading Files   
Files can be loaded by two methods; 1) browsing that allows for single and multiple file selection (preferred method) and 2) entering the path and filename allowing single file selection.     
  
**1. Browse** (single and multiple file selection) -  
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/2.0_Loadfiles.png)   
- Use the 'Browse' button to open a dialog box and select either one or multiple files so they appear in the 'File name:' box.  
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/2.1_Loadfiles.png)   
- Click 'Open' to confirm the file selection. This will populate the file list under the Processing > Data tab.  
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/2.2_Loadfiles.png)   
  
**2. Entering path and filename** (single file selection) - 
- Enter the full path, including filename, into the Data Files: dialog box and click submit.  
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/2.3_Loadfiles.png)   
- This will populate the file under the Processing > Data tab. Only one file at a time may be accepted using this method.  
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/2.4_Loadfiles.png)   
  
  
### Load Output folder    
- Select the Output Folder browse button.  
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/3.0_Output_Folder.png)
- Navigate to the desired folder and click 'Select folder'
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/3.1_Output_Folder.png) 
-This will populate the bar at the top of the screen with the output folder. In order to save the folder as the output location click "Submit"

![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/3.2_Output_Folder_Head.png)
- A popup box will open to confirm the location. Ensure this is where you want to just double check the output location is correct.

![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/3.3_Output_Folder_Confirm.png)   
- The output folder will then appear at the bottom of the software, beneath the processing box

![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/3.4_Output_Folder_Bottom.png)   
  
### Selecting files    
Files to be processed can be selected by two methods;  
  
1) individually checking the box next to the file name and path  
![image](uploads/17f8b4854e0ec3f9d99c394240aa6e12/image.png)  
  
2) clicking the 'Select all' button to select all of the files that have been loaded  
![image](uploads/ecf6698e6fe5835a8582a55a2a0209be/image.png)  
  
Use the 'Clear selection' button to remove all the selected files.  
![image](uploads/e77d4c3652996c74d9ca986e847d614b/image.png)  

### Processing files    
  - When the files to process have been selected, and results folder confirmed, select 'Submit' at the bottom of the page to start the processing.  
  
![image](uploads/8448648b3aee1fbef31b63c1b9d03813/image.png)  
  
- Click on the 'Status' tab to check the progress of the processing. The file(s) will display as *'Pending'*, *'Running'* or *'Complete'* in the progress column.  
**Pending:** the file is queued for processing  
**Running:** the file is currently being processed  
**Complete:** the file has finished processing and any outputs will be in the folder displayed under the 'Output' column.  

![image](uploads/6a78368fb3d183ff071a37dba463741a/image.png)  
  
- The status bar at the bottom of the status window summaries the current state of Wave. E.g. the number of files currently being processed by the software.
![image](uploads/dde92c41352d795cbc721cd64d2b19ae/image.png) ![image](uploads/c4f8e4ac12527d650aaad0b5b434debf/image.png)  
  

### Cancelling a process  
- If the status of a file is 'Pending', it is possible to cancel the processing for this file. To do so, select the file and click 'CANCEL' at the bottom of the Status page.  
  
{ADD SCREENSHOT WHEN HAVE THIS}
  

###  Configuration   
##### Monitor  
- The initial configuration is for Axivity, but this can toggled easily between to set the file type for processing.  
##### Resolution (in minutes)  
- More resolutions are supported and can be added by double clicking in the resolution box and typing the desired resolution for the output (in minutes).  
- Resolutions can also be removed by double clicking on the specific resolution until you can type to remove the number of minutes.  
##### Statistics  
- Statistics can be toggled with a checkbox if you wish to edit the statistics that are included in the output.    
- Use the scroll bar to view all statistics and checkboxes.
  
![image](uploads/f0fedcced09ed4adce0995137f22c48c/image.png)  
  
  
### Additional Settings    
- To edit additional settings, click 'View' at the top of the page and 'Settings'.  The following settings window will open:  
  
![image](uploads/486743b5455cb0086cf8b29332f80af6/image.png)  
  
##### Statistics  
Processing Epoch (seconds): The epoch at which the raw data is processed can be edited by clicking and typing in the 'Processing Epoch' box.
  
Noise Cutoff (milli-g): The threshold set for still bout detection can be edited by clicking and typing in the 'Noise Cutoff' box.  
  
##### Plotting   
  
Plotting can be switched on and off by toggling between 'Enabled' (to output plots) and 'Disabled' (to stop outputting plots).  
   
Additional epochs at which the plots are outputted can be added by double clicking in the 'Epoch' box and typing the desired epoch (in minutes).  
Plotting epochs can also be removed by double clicking on the specific epoch until you can type to remove the number of minutes.  
  
##### Thresholds  
The threshold categories can be edited by clicking and typing in the 'Start Point', 'End Point' and 'Increment' boxes.  
   
  
**Save changes**  
- Save any changes made by clicking 'Submit' and then 'OK' in the pop up window.  
  
**Default settings**  
- To change the settings back to the default, click 'Default', 'Submit' and then 'OK' in the pop up window.  
    
  
### Data Dictionary  
  
A data dictionary for the outputted variables can be viewed by selecting ‘View’ and ‘Data dictionary’.  The following window will appear:  
![image](uploads/571514ce4b36f42954393c99fc77007e/image.png)  
In this Data Dictionary pop up window, the variables can be sorted by {ADD SORTING LIST HERE}.  
Use the ‘Filter pattern’ box to search through variable names, variable examples or variable descriptions.  
![image](uploads/38fde6ae51ae3bf164abf8c550c10922/image.png)  
Use the ‘Filter column’ drop down box to change between these options for searching.  
![image](uploads/77d73f8e89f0a982a26b939acd55e20f/image.png)