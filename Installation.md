# **How to install the library step by step:**

 - ### Download the library latest version in the [Releases](https://github.com/mbpmm/Highscore/releases) tab

 - ### Extract the zip file "HighscoreLib-v1-X.zip" in your project directory. Inside the zip file you will find the library files in Debug and Release version with its respective include file.

 - ### For Visual Studio you'll want to right click on your project in the solution explorer and then click on Properties.
   - #### Next open Configuration Properties and then Linker.
   - #### Now you want to add the folder you have the HighscoreLib libraries in to Additional Library Directories,
   - #### Linker -> Input you'll add the actual library files under Additional Dependencies.
   - #### For the Header Files you'll also want to include their directories under C/C++ -> Additional Include Directories.