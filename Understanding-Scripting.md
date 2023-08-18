In the installation folder you will find a folder called "Scripts" Inside the Scripts folder you can add a new Folder for your code files. You can copy the "_Sample Script" folder to get a starting point.<br>
<br>
The ScriptConfig.xml contains the Configuration for the Script and how it is to be interpreted. Here is a quick run down:<br>
<br>
isUI: If true, a TabPage will be added to OpenVTT<br>
isActive: If true, script will be compiled<br>
Name: Name of the script<br>
Author: Name of the Author<br>
Description: What does the Script do<br>
Version: Version of the script<br>
File_References: List of Files for Compiling. Files will be merged in order.<br>
DLL_References: List of DLLs that are needed for the Script. DLLs have to be placed in the "Scripting_DLL References" Folder<br>
Using_References: List of Using declarions that your Script needs.<br>
<br>
If you have worked with C#-Scripts before, you know these 2 rules:<br>
- 1: Each script has to return something
- 2: The last statement in the Script shall NOT end with a ;
<br>
I obey these 2 rules inside of Open VTT.<br>
<br>
This means for you: just write normal code and your good to go!<br>
<br>
if your Script could not be compiled, you will get two files.<br>
<br>
_Error.txt: Contains the Error Message<br>
_Script.txt: The script that was attempted to compile, useful for finding the Error<br>
These 2 files get deleted uppon recompiling the script.<br>