The Research provides information about Git Version Management System. This Research will help me to look back at some commands and their meanings when needed. 

   Firstly, I want to highlight the difference between Git and Github. Git is a version control technology and helps its users to develop and track their projects individually or collaboratively. Whereas Github is a website that hosts a Git server program for holding our code.

**Git Repository** - is a place where the project and all its details, documentations, codes, versions are held. If the person deletes repository it means all of the projects will be lost. Working with repositories keeps development clean, organized and protected.

**Commands**

* init - initialize and create a new Git repository        
  _usage: git init [repository name]_
* clone - get already initialized repository from URL   
  _usage: git clone [url]_
* add - add one or more files to the stage area         
  _usage: git add [file]_         
  _usage: git add_
* commit - save changes to the local repository       
 _usage: git commit -m “[message]”_         
 _usage: git commit -a _
* status - lists all the committed files       
 _usage: git status_
* branch - list, delete and add branches       
_usage: git branch_         
_usage: git branch [branch name]_            
_usage: git branch -d [branch name]_          
* merge - merge specified branch history to the current branch            
_usage: git merge [branch name]_          
* pull: fetch and merge changes in remote server to the local directory     
_usage: git pull [repository link]_       
* push - sends specified or all branches to the remote repository         
_usage: git push [variable name] [branch]_        
_usage: git push -all [variable name]_