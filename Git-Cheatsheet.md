## Get things set up with Git and GitHub
### Set up Git locally

a. Download and install Git (http://git-scm.com/downloads)
b. If not in linux, open git terminal (Git Bash). In linux, it just works.
c. Configure your username and email:

Sign up for Github account (https://github.com)

`git config --global user.name <your user name>` \n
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

Source: https://www.reddit.com/r/learnprogramming/comments/7yf4f8/cheat_sheet_on_the_very_basics_of_github_and_git/
