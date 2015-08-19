This page gives a basic overview of Git. The actual commands to use will follow on further. I found the basics easy to learn, but you need to understand the jargon described on this page to get it. 

Git is a versioning system, which in principle can be used for any type of file. We will mainly use it for coding in R and thus limit our discussion here to using Git for collaborative coding in R.

There is also a much better and more detailed introduction by Damien Irving of the [Software Carpentry](http://software-carpentry.org/) on working with GIT. He works on the command line, which is educational, but also more complicated than using Git in the graphical user interface of RStudio. [Introduction in writing.](http://swcarpentry.github.io/git-novice/) [For visual learners.](https://www.youtube.com/playlist?list=PLkBeePYo-_VCXtMNGDboOL66V-P2-jAoM) The Software Carpentry has many more interesting [lessons](http://software-carpentry.org/lessons.html), from Rstat and Matlab, to Unix and databases ("Repo" links to related code, "site" to the actual lesson and "reference" to a short sheet with the main commands).

## Four places
There are four "places" with code in Git:
* Your local _directory_; Git is a decentralised versioning system that monitors a specific directory (and its subdirectories) with your code.
* A _staging area_ (index), where you put changed files before you commit them to your repository.
* _Your repository_, which is stored in a hidden subdirectory named .git.
* A _remote repository_, which could be any other Git user, but for us is _GitHub_.

## Moving code
You do your normal coding in your local directory. 

When you have finished some task, you can "_add_" (some of) the files you have changed to the staging area. This staging area makes it easy to commit multiple files, but not necessarily all files, to your repository.

To move the code from the staging area to your repository, you have to "_commit_" it. This step forces you to make a statement what the new version of the code is about. 

To move your code from your repository to the external repository, you have to "_push_" the code to GitHub. To download the latest external version from GitHub to your directory you use "_pull_". 

## Comments
I used to have testing code, alternative versions and additional analysis in my working directory next to the main software; now I keep those in two directories to keep the main code clean; you can also simply not commit such functions.

All versions you commit are stored forever in a hidden subdirectory called ".git". So you no longer have to worry about destroying your old code, you can always go back to an old version. (This also means that (especially often changing) data is best kept separate because otherwise you repository would become huge.)

Git being on your own harddisk is not a backup system (like some other centralised versioning systems), but used for collaborative coding with several people using GitHub, it is also a pretty good backup.