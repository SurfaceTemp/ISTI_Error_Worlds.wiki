You do your normal coding in you local directory. It is a good idea to first "pull" a fresh version of the software from GitHub, this reduces the number of conflicts when you "push" your new version up to GitHub and other people have been working on the same file.

When you have finished some task, you can put the files you have changed in the staging area. In RStudio "staging" just means clicking on the selection button in front of the filename(s) in the GIT tab (for me a tab in the top right panel, next to "environment").

![Screenshot of RStudion screen with Git](http://www2.meteo.uni-bonn.de/mitarbeiter/venema/internet/Screenshot_Git_RStudio_small.PNG)

To move the code from the staging area to your repository, you have to "commit" it. This forces you to make a statement what the new version of the code is about. A tip I saw too late was to keep this statement short (<50 characters) and if you want to add more information to insert a blank line in between.

To move your code from your repository to the external repository, you have to "push" the code to GitHub. RStudio will then ask for your GitHub username (email) and password.

To download the latest external version to your directory you use "pull". 

That's it.