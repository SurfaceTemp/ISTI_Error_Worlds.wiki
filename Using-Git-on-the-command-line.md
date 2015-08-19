You do your normal coding in you local directory. When you have finished some task, you can put the files you have changed in the staging area. It is a good idea to first "pull" a fresh version of the software from GitHub, this reduces the number of conflicts when you "push" your new version up to GitHub and other people have been working on the same file.

When you have finished some task, you can add the files you have changed to the staging area:
```
GIT add <filename>
```
To move the code from the staging area to your repository, you have to "commit" it. This forces you to make a statement what the new version of the code is about. A tip I saw too late was to keep this statement short (<50 characters) and if you want to add more information to insert a blank line in between. All versions you commit are stored forever in a hidden subdirectory called ".git". 
```
GIT commit -m <"why you made this change">
```
If you forget the -m, Git will open your favourite text editor to make the comment.

To move your code from your repository to the external repository, you have to "push" the code to GitHub. To download the latest external version to your directory you use "pull".

On the command line, you first have to name the remote repository:
```
git remote set-url origin https://github.com/SurfaceTemp/ISTI_Error_Worlds.git
```
or
```
git remote add origin git@github.com:SurfaceTemp/ISTI_Error_Worlds.git
```
Then you can pull the data from the remote repository to your local repository:
```
git pull origin master
```
Later you will have to do the reverse:
```
git push master origin
```
Then it asks for your user name and keyword.