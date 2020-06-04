## GIT

- GIT Commands
    - git status: status of the git
    - git add: to add the file to the git stage. 
    - git rm --cached FileName   // its works exactly revers of add. means Whatever we have added , it will delete from stage. 
    - git commit:
      git add filname
      git commit -m "message"
      git commit -am "Commit message"     //this is express commit instead of first add and then commit.
      
    - git show   : To show the history of last commit.
    - git log: To see the history of the all commits. 
    - git log --oneline: to see the history in one line.
    - notepad file.txt : to open a file.

    - Backout already added changes:

       notepad README.md      // open a file and change something. <br/>
       git add .   // it will add to the stage. <br/>
       So if we want to revert back the changes which we have added at line 1. please see below<br/>

       git reset HEAD README.md   // file name<br/>
       git checkout -- README.md  // Now its done reset to previous. <br/>

If we want revert back the changes:
git reset 4ced31c4d5c1e870d5f
git push --force

    - Alias: If its a longer command, we can add it as a alias. 

      git config --global alias.hist  "log --oneline --graph --decorate --all"     // it will adds to the global alias <br/>
      git config --global list     // if we want to see all the added alias commands. <br/>

    - Delete and Rename the file:
      git rm filename.txt <br/>
      git mv filename.txt filename2.txt<br/>
      If we didn't use git rm/mv commands or if we are using direct operating system supporting commands we have to use <br/>
      git add -u   // to track rm- deleted and mv-renamed files.<br/>
      git add -A   // To track and staging of all files deleted/renamed files. <br/>

   - Excluding Unwanted Files

     mate/notepad -gitignore   // it will open text pad, so there we need add all files which we want exclude. <br/>

   - Difference :

     git diff:   To see the difference before changes and after change. It will show in command prompt. <br/>
     git difftool : to see the difference in Difftool instead of cmd.<br/>
     git diff master branch1  : to see the difference of master and another branch<br/>

   - Merging: First switch to the branch/master to where you want to merge your changes.
 
     git checkout master    // want to merge changes from branch1 to master. So checkout master branch.<br/>
     git merge branch1    // it will merge the branch1 branch changes in to the master. Thats all. <br/>

  - Deleting branch: Once we merged all branch changes in to the master. No need to maintain branch, so we can delete the branch. 
    
     git branch -d branchname.<br/>

  - GIT Tagging: After commits, if we want mark it as a Milestone release , we can mark it as tags. Tags are just labels, we can mark it as any arbitrary commit point. 

    git tag tagname   // to mark it as a tag.<br/>
    git tag --list   // to see all the list of tags.<br/>
    git tag -a V1.0 -m "Release 1.0"  //Annotated tags.  <br/>

   Diff between annotated tag and general tag: If we want to see the info of list of files which we have modified and commits all we can see if we use annotated tags. How can we see?, See below<br/>
   git show V1.0
  

    git tag -d tagname    // to delete the tags. <br/>

  - GIT Stashing: If we don't want to commit the middle of the working file, and want to commit other file we will use Stashing. Whatever we use stashing we not going to loose the changes which we have made.  

    git stash      // to stash the already modified changes and revert back to previous commits.<br/>
    git stash list    // to see the list of stashes<br/>
    git stash pop   // To revert back the stashing changes. <br/>

  - GIT RESET and Reflog:
    RESET is is 3 types: <br/>
    - SOFT: It will change to the different commit point and also maintains the current modified files. least distraction. Only head will change to the branch. <br/>

       git reset 25219da --soft<br/>
    - MIXED: Its a Default one. It almost works likes as SOFT. All files will be unstaged.<br/>
       git reset 25219da --mixed<br/><br/>
    - HARD: Its most distraction one. We will loose all the pending changes will be wiped out. Its a hard reset to the commit point. <br/>
       git reset 25219da --hard<br/> 

  - GIT Reflog: Git log shows all the commits which we have made. RefLog shows all the actions which have a made. If we want to move back/forwards commits. We will use reflog. 
  
      git reflog      // to show the all the actions. <br/> 
      git reset 25219da --hard  // to move to the branch. 
    
  - GIT Revert: Rebase would revert to the previous commit in locally, if we want to revert back the Remote commits. we will use GIT Revert. 

     git Revert HEAD~1  // this 1 means, it will revert back to the previous 1 commits. We can mentioned any number. 



    

     



  
