For automated testing, we use the [Jasmine framework](https://jasmine.github.io/). The tests are located under the directory `spec`. Since we need to mock the GitHub APIs locally via the tests, we require sample payloads. These are stored under `fixtures` directory as `json` files. You can see an example of how the sample payloads are used in _[checkIssueLabelsSpec.js](https://github.com/oppia/oppiabot/blob/02f075d7008c1c25c5fa89aff18307e5ec8deb2f/spec/checkIssueLabelsSpec.js#L21)_
***

The directory structure for tests is as follows:

`fixtures`  
 |-- `pullRequestPayload.json`: The payload which resembles the opening of a pull request.  
 |  
`spec`  
 |-- `support`    
 | &nbsp;&nbsp;   |-- `jasmine.json`: The jasmine configuration file.   
 |-- `oppiabotSpec.js`: The spec file containing the tests.  


***

A quick introduction on how to write tests using jasmine can be found [here](https://jasmine.github.io/pages/docs_home.html).

***

This project achives almost full coverage, you need to make sure that your tests are comprehensive and cover all lines and branches. In order to understand the output of the test coverage this [StackOverflow answer](https://stackoverflow.com/a/36697606) might be helpful. 
