1. You need to check whether your changes should be done in GitHub Actions code (_actions_ folder) or in probot code (_lib_ folder), depending on where the existing code currently lies. If you need to create a new file, do it using GitHub Actions.
    
    1. If you need to do your changes to GitHub Actions code you can see [migration guide](https://github.com/oppia/oppiabot/wiki/Migrating-to-Github-Actions) and it might help you to do your changes.
    2. If you need to do your changes to probot you should first check whether you can also migrate the feature to GH Actions and if yes then follow the [migration guide](https://github.com/oppia/oppiabot/wiki/Migrating-to-Github-Actions).
    3. If it is not easy to migrate the feature you can just modify it. The common flow of probot is:
        1. In _constants.js_ we have different events and checks that are executed when the event is triggered. Also in this file we assign different checks to different events for each repository. You first need to understand which check you want to modify.
        2. In _index.js_ we have a code that calls different functions for different checks. So after you have identified the check you want to modify you can find the function that you need to modify here.
        3. The functions that you need to modify are in _lib_ folder.
        4. After you have done your changes you should make sure to update the tests, you can find the [instructions here](https://github.com/oppia/oppiabot/wiki/Automated-Tests).
2. After you've done your changes create PR, get it reviewed and merged. 
3. After your PR is merged make sure that someone with deploy priviledges deploys your changes to production.