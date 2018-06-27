To prevent any kind of regressions from ending up in production, we follow a manual testing matrix for each pull request before it is merged into master. This matrix is based upon the [various functions](https://github.com/oppia/oppiabot/blob/master/README.md#oppiabot) performed by the bot.

***

**Heads up**: All these tests need to be performed by setting up your own version of the oppiabot on a server (preferably Heroku). Refer to [this](https://github.com/oppia/oppiabot/wiki/Deploying-your-own-instance-of-the-oppiabot) page for further details.

The matrix is listed below:  
1. CLA Check:
   - **Test Case 1**: The bot should put up `PR: don't merge - NEEDS CLA` label and a comment when a developer who has not signed the CLA opens a pull request.
     * Install _your version_ of the bot on a test repository.
     * Set the environment variable `SPREADSHEET_ID` to point to one of your own sample Google Sheets.
     * Now open a pull request on the test repository from any branch. **The bot should put up `PR: don't merge - NEEDS CLA` label and a comment `Hi! @<PR-Author>. Welcome to Oppia! Please could you follow the instructions here to get started ? You'll need to do this before we can accept your PR. Thanks!` on the pull request, as soon as it is opened.**
     
   - **Test Case 2**: The bot should remove the label once the developer signs the pull request and comments on the PR thread post signing.
     * Next, manually enter your GitHub username in the sample Google Sheet.
     * Now ping the pull request thread with any message. The bot will check your GitHub username against the ones in the Sheet. If the username is found, it will remove the earlier added label. **In this case, since the name has already been added, the bot should remove the label post the comment.**
     * Carry out the same process _simultaneously_ for atleast 4 to 5 pull requests. This step is necessary for load testing.

2. Merge Conflict Check:
   - **Test Case 1**: The bot should put up `PR: don't merge - HAS MERGE CONFLICTS` label and post a comment on all open pull requests having merge conflicts.
     * Create at least 15 to 20 pull requests with deliberate merge conflicts on your test repository before installing the bot.
     * Install _your version_ of the bot on the test repository.
     * This installation will trigger the merge conflict check and **the bot should put up `PR: don't merge - HAS MERGE CONFLICTS` label and post a comment** `Hi @<PR-Author>. The latest commit in this PR has resulted in a merge conflict. Please follow this link if you need help to resolve the conflict. Thanks!` on _all_ pull requests having merge conflicts.**
  
   - **Test Case 2**: The bot should remove the label automatically on its next run for all open pull requests whose conflicts have been resolved.   
     * Resolve the conflict for any of the pull requests and wait for the bot to shoot up. You can also restart the server (or Heroku dyno) to fire up the bot instantaneously.
     * **The bot should remove the above-added label from all the pull requests which earlier had merge conflicts but which have been resolved now.**
     * The important part of the manual test for this check is the load, that is, the number of _open_ pull requests present for the bot to scan. The higher is the number, the better is the manual testing. 15 to 20 pull requests might be perfect for this test.


Once the changes made by you pass both the automated as well as manual tests, feel free to submit a pull request.