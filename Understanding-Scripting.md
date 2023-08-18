In the installation folder you will find a folder called "Scripts" Inside the Scripts folder you can add a new Folder for your code files. You can copy the "_Sample Script" folder to get a starting point.

The ScriptConfig.xml contains the Configuration for the Script and how it is to be interpreted. Here is a quick run down:

isUI: If true, a TabPage will be added to OpenVTT
isActive: If true, script will be compiled
Name: Name of the script
Author: Name of the Author
Description: What does the Script do
Version: Version of the script
File_References: List of Files for Compiling. Files will be merged in order.
DLL_References: List of DLLs that are needed for the Script. DLLs have to be placed in the "Scripting_DLL References" Folder
Using_References: List of Using declarions that your Script needs.
If you have worked with C#-Scripts before, you know these 2 rules: 1: Each script has to return something 2: The last statement in the Script shall NOT end with a ;

I obey these 2 rules inside of Open VTT.

This means for you: just write normal code and your good to go!

if your Script could not be compiled, you will get two files.

_Error.txt: Contains the Error Message
_Script.txt: The script that was attempted to compile, useful for finding the Error
These 2 files get deleted uppon recompiling the script.