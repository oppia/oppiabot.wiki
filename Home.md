# Oppiabot

***
<p align="center">
    <img src="https://github.com/oppia/oppiabot/blob/master/images/oppiabot-display-image.png">
</p>

Oppiabot is a GitHub app built with [probot](https://github.com/probot/probot). It acts as a helper for the Oppia code repository to maintain the development workflow. It is hosted on [Heroku](https://www.heroku.com/).

Here is the full list of what Oppiabot does:

1. **Detects merge conflicts and emails contributors accordingly**  
     * **Trigger**: A change is merged to develop.  
     * **Action**: Checks all open pull requests for merge conflicts. If there exists any pull request which has a merge conflict, the bot puts up a "PR: don't merge - HAS MERGE CONFLICTS" label and pings the pull request thread by the following message:  
         > Hi @{PR-Author}. The latest commit in this PR has resulted in a merge conflict. Please follow this [link](https://help.github.com/articles/resolving-a-merge-conflict-using-the-command-line/) if you need help to resolve the conflict. Thanks!  

         If the author resolves the conflict before the next run of the merge conflict check, the bot automatically removes the merge conflict label.

2. **Detects whether a contributor has signed the CLA**
     * **Trigger**: A pull request is opened.
     * **Action**: Checks whether the author of the pull request has signed the CLA. If the author has not signed it, the bot puts up "PR: don't merge - NEEDS CLA" and pings the pull request thread by the following message:    
         > Hi! @{PR-Author}. Welcome to Oppia! Please could you follow the instructions [here](https://github.com/oppia/oppia/wiki/Contributing-code-to-Oppia#setting-things-up) to get started ? You'll need to do this before we can accept your PR. Thanks!  
  
         Once the author signs the CLA and pings the pull request thread with any comment, the bot rechecks whether the author has now signed the CLA. If the author has signed it, the bot automatically removes the label from the pull request.

3. **Detects whether a pull request is stale**
     * **Trigger**: This check is scheduled to run once in an hour.
     * **Action**: Checks whether an open pull request has become stale. A pull request is considered stale if it has not been updated for 10 days. Any change to a pull request is considered an update, including comments, changing labels, applying or removing milestones, or pushing commits.  
If the bot finds any open stale pull request following the above criteria, it puts up a "stale" label and pings the pull request thread with the following:  
         > Hi @author, I'm going to mark this PR as stale because it hasn't had any updates for 10 days.
  If no further activity occurs within **7 days**, it will be automatically closed so that others can take up the issue.  
         >If you are still working on this PR, please make a follow-up commit within **7 days** (and submit it for review, if applicable). Please also let us know if you are stuck so we can help you!   

         (Here, @author is a special keyword and is automatically replaced by the bot, with the actual author of the pull request).  
         As soon as the pull request is updated, the bot automatically removes the "stale" label.  
If the pull request is not updated within 7 days of it being marked as stale, the bot automatically closes it.  
 
<br>
<br>

***

Please go through the sidebar for links to other wiki pages.