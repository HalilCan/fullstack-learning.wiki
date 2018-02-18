Git/Github tutorials can make it seem like rocket surgery. It isn't. It is very easy to set up quickly. Below I describe how. It is a kind of minimal kernel to get your repository set up locally and at github.
Get things set up with Git and GitHub
Set up Git locally

a. Download and install Git (http://git-scm.com/downloads)
b. If not in linux, open git terminal (Git Bash). In linux, it just works.
c. Configure your username and email:

git config --global user.name <your user name>
git config --global user.email <your email address>

Sign up for Github account (https://github.com)

I would suggest registering using the email you used in your Git configuration above.
Do it up locally

    In your project folder, make a .gitignore file that has the names of things you don't want to be version controlled (e.g., docx, *exe, pycache folders, and anything else you want hidden).
    cd to your project folder, and enter git init. You know have a local github repository. You pretty much are done.
    git status to see what's up.
    git add . to add everything to staging area.
    git commit -m "my first commit!" to commit to repository

Now work on your project locally. When you have something cool, then commit it with commands 4 and 5. You are using git. Use git status to see what's going on in your repository.
Do it up remotely

    At github, point and click and such to create repository with project name that you want (e.g., foo). The url of the repository will be provided to you (e.g., https://github.com/yourname/foo.git).

    Connect your local repository to the remote one using that url you just got. At your terminal:

    git remote add origin https://github.com/yourname/foo.git

    Push your local repository to github:

    git push origin master
    It will ask you for your remote username and pw.

And now, whenever you have finished working on your local machine, just enter that same command from step 3 and your work will be pushed to github!
Have fun

There, you've done it. Go check out your repository at github. Share it. Pat yourself on the back for a sec. Now, get to work and write that code! Maybe add a readme file to your project, so people will be able to read about it: github will show it automatically for you. The above is 99% of what I do with my little one-person projects. Once you hit a snag or need more information about more complicated stuff, you will be able to get it at stack overflow or google or via a book.
