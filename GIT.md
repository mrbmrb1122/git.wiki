## GIT

- GIT Commands
    - git status: status of the git
    - git add: to add the file to the git stage. 
    - git commit -m "message"
    - git show   : To show the history of last commit.
    - git log: To see the history of the all commits. 
    - notepad file.txt : to open a file.

    - Backout already added changes:

       notepad README.md      // open a file and change something. <br/>
       git add .   // it will add to the stage. <br/>
       So if we want to revert back the changes which we have added at line 1. please see below<br/>

       git reset HEAD README.md   // file name<br/>
       git checkout -- README.md  // Now its done reset to previous. <br/>

    - Alias: If its a longer command, we can add it as a alias. 

      git config --global alias.hist  "log --online --graph --decorate --all"     // it will adds to the global alias <br/>
      git config --global list     // if we want to see all the added alias commands. <br/>

    - Delete and Rename the file:
      git rm filename.txt <br/>
      git mv filename.txt filename2.txt<br/>
      If we didn't use git rm/mv commands or if we are using direct operating system supporting commands we have to use <br/>
      git add -u   // to track rm- deleted and mv-renamed files.<br/>
      git add -A   // To track and staging of all files deleted/renamed files. <br/>

   - Excluding Unwanted Files

     mate/notepad -gitignore   // it will open text pad, so there we need add all files which we want exclude. <br/>




  
