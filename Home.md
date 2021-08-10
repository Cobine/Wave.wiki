----
- [Introduction](#introduction)
- [Resources](#resources)
  * [Setup](#setup)
  * [User Guide](#user-guide)
- [Help & Community](#help---community)
  * [FAQ](#faq)

## Introduction 

Wave is a Python library for the processing of waveform accelerometery data. Wave provides an efficient and user-friendly way of processing data without the requirements of dedicated computer clusters. 

WAP.exe is a portable exe for the processing of waveform accelerometry data from binary AX3 or GENEActiv files to give intensity and/or orientation of monitor statistics at specified time resolution(s). It incorporates the standalone script, https://github.com/MRC-Epid/wap_one_step_process, which also makes use of https://github.com/MRC-Epid/pampro. 

The process currently only supports .cwa (AX3) or .bin (GENEActiv) binary files. 

To run we open the exe. The initial configuration is for axivity, but this can be toggled easily between the two options.  

More resolutions are supported and upon execution of the files automatically sort the resolution to create a list. 

Statistics can be toggled with a checkbox. 

To load a file either enter the full path, including filename, into the data files: dialog box and click submit. This will populate the Data tab under the header Processing. Only one file at a time may be accepted using this method. Another, more convenient method, is use the browse button which will open a dialog allowing the user to select multiple files. When submitted this will, again, populate the list under the Data tab. The output folder is selected in a similar way although only one folder may be submitted, and stored, and any subsequent submission will overwrite that stored folder name.  

## Resources

- [Introduction](Introduction)
- [Releases](https://github.com/Cobine/Wave/releases)
- [Tutorials](Basics)
- [Examples](Examples)

### Help & Community 

- [Gitter](https://gitter.im/MRC-Wave/Support)
- [FAQ](FAQ)
 
## Getting Started

The quickest way of getting started with Wave is by downloading the latest [executable](https://github.com/Cobine/Wave/releases) along with the example [files](https://github.com/Cobine/Wave). Please read the [Tutorials](Basics) page for general advice or for more specific queries, as well as technical support, please visit the Wave community [Gitter](https://gitter.im/MRC-Wave/Support) page.







