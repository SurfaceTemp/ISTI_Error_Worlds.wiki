This page will provide some more detailed information for developers on the use of GitHub and some coding conventions to keep the code looking somewhat uniform.

## Information sources
[Commands for using our Wiki](https://help.github.com/articles/github-flavored-markdown/)
These commands can also be used in the README.md file. The extension .md stands for MarkDown, the default version of the GitHub Wiki. Official MarkDown is different however and also the Wiki and the README are a little different.

[Short GIT info as reference.](https://training.github.com/kit/downloads/github-git-cheat-sheet.pdf)

## Coding conventions
Please try to use one file per function. The more functions we use the less conflicts there will be when multiple people are coding simultaneously. Small helper functions for just one function can be put in the same file. Important.

Please use comments in the code to explain the use of the code below. For longer functions, you may even want to consider to give parts explicit section numbers like in an article to make the structure clearer. Important.

Please use descriptive variables and function names. I use CamelCase for variables and link_words_together with underscores for functions to make variable and function names visually more different. Not that important, but nice if you write new code anyway.