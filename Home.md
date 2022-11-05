GIT:  

What is Git? 

Git is an open-source distributed version control system. Git is a client software which can be used to track different versions of your files. 

What is Version Control? 

Version control is a system that records changes to a file or set of files over time so that you can recall specific versions later if something goes wrong. 

Ex: Git is kind of gate keeper. 

What is Github? Gitlab, Bitbucket, Azure Devops 

Github is central repository which will host all your projects in a common location to share with your team members or contributors. 

Github is kind of library where you will take a book from library and you complete your revision then you handover it to library and someone else will pick the same book.  

 

Git installation:  

The below documentation is so clear of Git installation. Hence, I'm not documenting any steps. Simply provided the below link 

[Git Guides - install git · GitHub](https://github.com/git-guides/install-git) 

 

How to convert a normal project into git project 

 Go to the project main folder and open command prompt then type the command git init 

 

After entering the above command, you will see a hidden folder with .git extension 

 

Why do we need Git & GitHub?  

These tools allow the development team working with a better collaboration. 

Keep track of progress 

Ability to go back to working software version 

Easily add someone else work 

Ex: Explain with 10 members team working on a single project 

 

How to configure your email id & Name for git: 

Type git config –list in the command prompt. This will give you the list of properties which you can setup to track each commit. 

 

Setting UserName & Email address 

Git config --global user.name ”Kamesh” 

Git config --global [user.email ”kameswararao.gandru@gmail.com](mailto:user.email=%E2%80%9Dkameswararao.gandru@gmail.com)” 

 

How to clone a git repository 

How to check status of the modified files 

What are different stages do git goes through 

 

 

Git Different memory areas 

 

 

Viewing commit history: git log command will give history of your commits (history of staged files) 

If there are no prior commits and if I want to remove a file from git tracking 

   Git rm –cached filename --> FIle will be removed from tracking area to untracking area 

Git restore –staged filename -->  

 

How to add a file to local (git add .) 

How to untrack file (git rm –cached filename) 

How to commit (git commit –m “Commit message”) 

How to check commit history (git log) 

 

Suppose, you committed a file to staging area --> bring back that particular file from staging area to unstaging area..  this we can do with the help git restore. (will cover tomorrow) 

 

How to clone a remote repository (github) 

 

How to push your local changes to github  

 

What is git branch ?