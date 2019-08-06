Welcome to the Tutorials wiki!

**Step 1: Join the GitHub Team**

Our GitHub Team URL is https://github.com/ysl-lab (you won’t see other private repositories if you are not a member yet). First, you need to get your own personal GitHub account by signing up at https://github.com/join. After you can successfully be logged in, let your PI (or the GitHub Admin) know about your account name so you can be added to the member list.

After being invited, you will receive the invitation in your email. Accepting it will direct you to the ysl-lab where you could view, edit and contribute to the team repositories.

**Step 2: Install Git**

Apple git comes with Mac, to check your git version:
      
      git --version

And you will see something like:

      git version 2.20.1 (Apple Git-117)

Our school cluster also has git installed, the git version is

      git version 1.7.1

You can also download and install your own git: https://git-scm.com/downloads. Check “git --version” again to make sure the wanted version is seen.

**Step 3: Setup your profile and get familiar with Git commands**

First, you want to set up your profile by entering your name and email:

      git config --global user.name "your Full Name"
      git config --global user.email "your Email"

Check that everything is correct:

      git config --global --list

Modify everything at the same time:

      git config --global --edit

Cheatsheet:
https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf


**Step 4: Contributing to existing codes**

First clone with HTTPS:
get the URL of your repository of interest, for example, if you want to use Create-CP-from-seq, go to https://github.com/ysl-lab/Create-CP-from-seq, get its URL from the green button, shown as https://github.com/ysl-lab/Create-CP-from-seq.git

In a local directory (on your laptop or on the cluster), clone the scripts you would like to use and modify using:

      git clone https://github.com/ysl-lab/Create-CP-from-seq.git 

A local copy is generated for your usage.
When you want to modify certain files in this folder, change it locally, add and commit the changes, then push it back to the origin branch.

      git add [changed file]
      git commit -m “your brief description”
      git push

**Step 5: Creating your own repository**

Under construction
