# Get things set up with Git and GitHub
## Set up Git locally

1. Download and install Git (http://git-scm.com/downloads)
2. If not in linux, open git terminal (Git Bash). In linux, it just works.
3. Configure your username and email:

Sign up for Github account (https://github.com)

`git config --global user.name <your user name>`

`git config --global user.email <your email address>`

I would suggest registering using the email you used in your Git configuration above.
## Create and Commit

In your project folder, make a .gitignore file that has the names of things you don't want to be version controlled (e.g., docx, *exe, pycache folders, and anything else you want hidden).
`cd` to your project folder, and enter `git init`. You know have a local github repository. You pretty much are done.
`git status` to see what's up.
`git add .` to add everything to staging area.
`touch .gitignore` to create a gitignore file, which you should populate with files specific to your session, so that you do not break the repo.
`git commit -m "my first commit!"` to commit to repository

Now work on your project locally. When you have something cool, then commit it with commands 3 and 5. You are using git. When you create new files, use <git add> to add them to the repository. Use git status to see what's going on in your repository.

## Pushing

At github, point and click and such to create repository with project name that you want (e.g., foo). The url of the repository will be provided to you (e.g., https://github.com/yourname/foo.git).

Connect your local repository to the remote one using that url you just got. At your terminal:

`git remote add origin https://github.com/yourname/foo.git`

Push your local repository to github:

`git push origin master`
It will ask you for your remote username and password.

And now, whenever you have finished working on your local machine, just enter that same command from step 3 and your work will be pushed to github!
Have fun

Now, you can add a readme file to your project, so people will be able to read about it: github will show it automatically for you. Once you hit a snag or need more information about more complicated stuff, you will be able to get it at stack overflow or google or via a book.

# Adding an existing project to GitHub using the command line

1. Create a new repository on GitHub. To avoid errors, do not initialize the new repository with `README`, license, or `gitignore `files. You can add these files after your project has been pushed to GitHub.
2. Change the current working directory to your local project. (using `Terminal` or `git bash
3. Initialize the local directory as a Git repository.
`git init`
4. Add the files in your new local repository. This stages them for the first commit.
`git add .`
> Adds the files in the local repository and stages them for commit. To unstage a file, use 'git reset HEAD YOUR-FILE'.
5. Commit the files that you've staged in your local repository.
`git commit -m "First commit"`
> Commits the tracked changes and prepares them to be pushed to a remote repository. To remove this commit and modify the file, use 'git reset --soft HEAD~1' and commit and add the file again.
6. Copy remote repository URL field at the top of your GitHub repository's Quick Setup page, or copy the repository URL after the setup is over.
7. In the Command prompt, add the URL for the remote repository where your local repository will be pushed.
`git remote add origin > remote repository URL`
> Sets the new remote
`git remote -v`
> Verifies the new remote URL
8. Push the changes in your local repository to GitHub.
`git push origin master`
> Pushes the changes in your local repository up to the remote repository you specified as the origin


### Sources: 
* https://www.reddit.com/r/learnprogramming/comments/7yf4f8/cheat_sheet_on_the_very_basics_of_github_and_git/
* https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/