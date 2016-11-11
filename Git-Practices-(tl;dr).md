Hello, fellow potatoes! This tutorial is a simplified version of Git Practices. If you want an in-depth approach, check out Gavin's Git Practices page. With that, let's begin.

    git fetch origin master
    git checkout -b <feature-name> origin/master

Work on your feature, adding changes and making commits. Once this is finished, push your feature to `origin`.

    git push origin <feature-name>

Then, make a pull request (see Github Practices if you don't know how). If Github tells you that your changes cannot be merged:

    git fetch origin master
    git rebase origin/master <feature-name>

If there is a conflict, resolve them and use `git add` to stage them. Then, `git rebase --continue`. Repeat until the rebase session ends.

    git push -f origin <feature-name>

Now, go back to beginning and begin working on a new feature. :)
***

### NOTES
- Master can be updated smoothly if you never work on it. So, don't work on it and there should be no problems when pulling.
- The hard part will be the inevitable conflicts that arise when rebasing. We will cover this in another tutorial.
- Never work on a branch after its pull request is accepted. If you do, go to Git Practices. 
- This is assuming that this is the first time you are working on feature-name. If this is not the case, go to Git Practices.
- If anything else goes wrong, go to Git Practices or ask the team for help.