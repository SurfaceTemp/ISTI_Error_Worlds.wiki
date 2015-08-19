This page describes how to install Git on your computer and how to download and start working with our code.

## Installing Git
Working with Git and GitHub is very easy in [Rstudio](https://www.rstudio.com), a graphical development environment for Rstat with debugger. All code up to now is in R, a debugger is really nice and Git is easy in RStudio, thus this is probably best option. (We will also use Phyton later on for some data intensive tasks.)

RStudio has a clear page on [working with Git in RStudio](https://support.rstudio.com/hc/en-us/articles/200532077?version=0.98.1073&mode=desktop).

For Windows it recommends this [Git software package](http://git-scm.com/downloads), which nicely integrates with your Windows Explorer. Most of the command line statements mentioned can be found in the context menu (right mouse key) of your Explorer. You can also find the "Git Bash" in the context menu, a command window where you can type all commands.

## Configuring Git
In the context menu you can also find a link to "Git Gui", a graphical user interface to Git. Here you need to identify yourself (you do this only once). Go to Edit|Options and fill in your user name and email.

To identify yourself on the command line you have:

git config --global user.name <"your name">

git config --global user.email <"your email">

## Installing our code
After installing Git, you have to tell RStudio where to find the Git binary (at least for my windows machine). You set this in the RStudio menu Tools|Global options|Git/SVN). 

Then you start a new R project. You get three options:
* New directory: start from scratch with a new R project.
* Existing directory: convert an existing directory with code into a R project.
* Version control: download a project from a remote repository, in our case GitHub.

Choose "Version control" and then clone our Git POST repository to a directory of your liking.

You can also make a clone of this repository to your own GitHub directory and then work from that.

Working on the command line you have to make your own repository first by, for example, typing:

$ mkdir error_worlds

$ cd errors_worlds

Then we tell Git to make the directory a repository:

$ git init

And link this local Git repository to the remote repository:

$ git remote add origin https://github.com/SurfaceTemp/ISTI_Error_Worlds

Git now monitors your directory and will notice if it is not up to date compared to the repository. You can see this typing:

$ git status