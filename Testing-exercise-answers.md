# Our environment
We provide you with complete runtime environment inside our JenkinsCI docker image.
You can use any of the technologies listed below:

- MongoDB
- NodeJS
- Java Development Kit
- Webdriver

# Real browser support
For Webdriver / Protractor usage you can also use Chrome or Firefox browser,
to make the best use of the functions that they provide.

# How it works
Here is an example of how we run tests on your exercise:

##### 1. User create trial.

##### 2. User should be able to clone(using git version control system), implement and run tests locally
by running `npm test` command.

##### 3. When user is done with his answer, he pushes specific branch with answer to our remote.
It is important to note that force pushes are not allowed.

##### 4. When new branch is pushed our server check if this is first answer(we only allow for one answer per branch), 
if that is true it is queued in our JenkinsCI - otherwise it is rejected.

##### 5. The status of trial branch is updated to `ANSWERED`

##### 6. When JenkinsCI is done with all requests that were issued before the user has pushed his answer, we run a build against this specific branch:

        To provide your application with all necessary dependencies:
        * npm install
        * bower install (if bower.json configuration is found)
        
        To test the application:
        * npm test (main npm task to run tests in your application)
        
    Your npm test configuration can include any tests as long they doesn`t require any external
    binaries(you can, however use binaries from npm repository).
    
    We encourage you to use Grunt for running your tests, however you are free to do as you like.

##### 7. Having the results from the tests we provide user with reports for unit, e2e tests as well as tests coverage and jshint report. 

The branch status is updated according to data provided below:

    The reports need to be provided by running `npm test` command. They are supposed to be in
    JunitXML format(for unit and webdriver e2e tests) and Cobertura Coverage Xml for coverage.
    Here are a few scenario examples:

        User pushed answer with all tests passed:
        * the build is marked as Success
        User pushed answer with any incorrect answer:
        * the build is marked as Failed
        User pushed answer with correct answer but incorrect jshint and exceeded the threshold:
        * the build is marked as Unstable, but RealSkill show this value as Failed
        
    Having all the reports parsed, our server provide you with specific data for the pushed branch,
    all of that is integrated into RealSkill in trial details view.

##### 8. Trial owner along with test owner can view the answer.


You can find some example configurations there:
- [Unit, E2E and Coverage](https://www.google.com "Unit, E2E and Coverage")
- [Unit, E2E](https://www.google.com "Unit, E2E")
- [E2E](https://www.google.com "E2E")
- [Unit](https://www.google.com "Unit")
- [E2E, Coverage](https://www.google.com "E2E, Coverage")
- [Unit, Coverage](https://www.google.com "Unit, Coverage")