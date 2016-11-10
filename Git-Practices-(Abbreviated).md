Hello, fellow potatoes! This tutorial is an extremely simplified version of Git Practices. If you want an in-depth approach,
check out Gavin's Git Practices page. With that, let's begin.

    git checkout master
    git pull origin master
    git checkout -b <feature-name>
    # Work on your feature, adding changed/new files and making commits.
    # When finished, continue with next step.
    git checkout master
    git pull origin master
    git checkout <feature-name>
    git rebase master
    # If there is a conflict, git add the files that you have resolved
    # Then, git rebase --continue
    git push origin <feature-name>

Once this is finished, see GitHub Practices to make a pull request. Then, go back to beginning and begin working on a new feature.
***

DISCLAIMERS: 
- Master can be updated smoothly if you never work on it. So, don't work on it and there should be no problems when pulling.
- The hard part will be the inevitable conflicts that arise when rebasing. We will cover this in another tutorial.
- Never work on feature-name after you push. If you do, go to Git Practices. 
- This is assuming that this is the first time you are working on feature-name. If this is not the case, go to Git Practices.
- If anything else goes wrong, go to Git Practices or ask the team for help.

