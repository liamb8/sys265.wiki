
# Installing Git
To install Git if not already installed on a Linux system like Centos 7 or 8 use 'sudo yum install git' this will download the most recent git packages.

For installing Git on Windows you can download it via the website https://gitforwindows.org/ and clicking on the Windows 32 bit or 64 bit version. 

# Cloning Repo Onto System
To clone/download the repository onto your system use 'git clone (repository link) this works on both Windows and Linux the same way.

Example: git clone https://github.com/liamb8/sys265.git

# Adding To Repo
To add documents to the repository you need to go to the directory which the repository is located at. For example if it's located on the Desktop you can do 'cd Desktop' and then 'cd (filename)' for the repository. After this just change directories to the one you want to be in within the repository or add files directly into the home directory.

# After Adding Files
After adding files to the repository that you downloaded on the system you need to add each file that you changed or created to git. This can be done through 'git add (filename)'. After this you need to commit the changes to git by doing 'git commit -m 'Changes Made'. 

# Saving Changes To Repo
To save the changes you did to the repository and the files within it you will need to push it back to the repository that you have on github or elsewhere it may be. This can be done by using 'git push' which will push all changes made to the files that you added to the commit when using 'git add'. 


After all those steps the changes made to the files in the repository will be updated on your repository. 