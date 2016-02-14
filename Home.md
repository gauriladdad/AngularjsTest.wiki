Welcome to the AngularjsTest wiki!

After exploring AngularJS a while back, this is my first attempt at automation, configuration for generation of code coverage report and integration with Jenkins CI. I have used [ToDo MVC application](https://github.com/tastejs/todomvc/tree/gh-pages/examples/angularjs-perf) in AngularJS flavour.

## Unit tests 

The tests are written using **Jasmine**. **Karma** has been used for the purpose of running unit tests. Karma is a JavaScript test runner that works by launching different browsers and running tests against each of them. I have configured it to run the tests on Chrome browser. I also tried running tests against the popular PhantomJS browser for testing and it works well.

* To _only run unit tests_ please type in command prompt - `karma start test/karma-conf.js --single-run`

* **karma-jenkins-reporter** - In order to display the test result in Jenkins I have used this plugin. I have configured the test run such that upon each successful execution, an XML is generated under - **test\reports\test-client-report-_followed by current timestamp_**

*  I have enabled _autowatch_ feature of Karma. It executes the unit tests again whenever the JavaScript files or unit test specs changed. This is particularly useful in development as we don't have run the tests after every change in code/tests. (Similar configuration has been done with Grunt. More details are added under Grunt section below.)

Please refer to file [Karma-conf.js](https://github.com/gauriladdad/AngularjsTest/blob/master/test/karma-conf.js) for more configuration details. 


***

## Automation tests

For end to end testing of the application, I have used **Protractor**. Protractor is an end-to-end test framework for AngularJS applications. It allows the tests to be run in real browser, interacting with it as a user would. It is bundled with a web-driver manager, which starts a selenium server and outputs a bunch of info logs.

* To only run protractor tests independently, run following commands separately in 3 command prompts
> 1. `npm start`
> 2. `webdriver-manager start`
> 3. `protractor test/protractor-conf.js`

* The test run time and results can be located under - test\reports\guitest-xmloutput-_followed by current timestamp_

* **jasmine-reporters** - In order to display the test result in Jenkins I have used this plugin. I have configured the test run such that upon each successful execution, an XML is generated under - **test\reports\guitest-xmloutput-_followed by current timestamp_**

**grunt-protractor-coverage** - This plugin is used to generate the coverage of code by Protractor. I have configured the test results to be generated in HTML format under _coverage_ folder. The same is published under Jenkins as an HTML report.

Please refer to file [protractor-conf.js](https://github.com/gauriladdad/AngularjsTest/blob/master/test/protractor-conf.js) for more configuration details. 

(Note: I have installed selenium and protractor globally. Selenium standalone web-driver - This is what will automate the browser to run your tests.)
***

## Grunt

Grunt is a task runner that simplifies the automation of repetitive tasks. I have configured Grunt to run all the tests in a single go. Simply running command `grunt test` will execute unit test suite followed by automation test suite. I have also configured teh same to run via npm (specified in package.json).

***

## Jenkins CI 

I have also configured the project on Jenkins CI. As it's a github project, it's easy to connect it to Jenkins.
The tricky part is connecting and making it work with Node and grunt. Once configured correctly, it works well.

The following configuration has been done in Jenkins - 

1. Create a freestyle project. 
2. Specify github URL by clicking the checkbox - GitHub project
3. Under '_Source Code Management_' 

> * please select Git and specify your github credentials.
> * '_Branches to build_' field to deafult '_*/master_'

4. Under '_Build Triggers_' - select checkbox '_Build when a change is pushed to GitHub_'
5. Under '_Build Environment_' - '_Provide Node & npm bin/ folder to PATH_' - select local node js setup.
6. Since I am running Jenkins server on windows - under 'Build' create 2 windows batch prompt command

> * `npm install`
> * `npm test`

7. As part of **Jenkins pipeline**, two post build actions have been added 

>* _Publish Junit test result report_ : Test report XMLs has been set to point to 'test/reports/*.xml'. Through this the code coverage report has been linked with application. The screen shots of same can be seen at: 

[Junit test result report page 1](https://github.com/gauriladdad/AngularjsTest/blob/master/screenshots/test_result_page_1.png)

[Junit test result report page 2](https://github.com/gauriladdad/AngularjsTest/blob/master/screenshots/test_result_page_2.png)

> * _Publish HTML reports_ : HTML directory to archive has been set to point to 'coverage/Chrome 48.0.2564 (Windows 10 0.0.0)/'. The automation code coverage report has been displayed through this. A screen shot of same can be seen at:
[Automation code coverage report](https://github.com/gauriladdad/AngularjsTest/blob/master/screenshots/Automation_code_coverage_report.png)	


[Here is a brief snapshot of Jenkins home page for the project.](https://github.com/gauriladdad/AngularjsTest/blob/master/screenshots/snapshot%20of%20jenkins.png)