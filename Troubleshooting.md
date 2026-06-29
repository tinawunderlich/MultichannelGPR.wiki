Here is a collection of typical errors that occured and how to handle it.

# Problem with uigetdir or uigetfile
If you encounter an error related to the functions "uigetdir" or "uigetfile" (and especially if you are working under Windows) when starting a script:
Type `dir` in the Matlab command window and you will see a list of files in your current folder. See if you find some files called e.g. temp.temp or similar (*.temp). Delete them in the Matlab command window with `delete temp.temp` and try again.

This error occurs e.g. when you started a script and canceled during the selection of a folder. Then a temporary file will be written, which is corrupt and will prevent the proper running of the script.

# Problem with selection of folders
Normally, when you re-start a script again, the formerly chosen folder should be remembered automatically. If this is not the case, you might have spaces in your folder or file names. When you remove the spaces it should work.

# Linux user: clear allocated memory
In a terminal you can check the allocated memory and free it:
`#check for allocated memory ; 4GB is too less`
`free -h`
`sudo fallocate -l 32G /swapfile`
`sudo chmod 600 /swapfile`
`sudo mkswap /swapfile`
`sudo swapon /swapfile`
`#check again`
`free -h `
