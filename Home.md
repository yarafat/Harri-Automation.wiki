Welcome to the Harri-Automation wiki!


## Introduction:

This is a java based framework to run a predefined test suite against a predefined configurations.

## Setup:

This framework needs a java setup to become ready for run. All dependencies are included in the project so no need to add any jar.


## Features:

Maps test scenarios onto a selenium 2 commands.
Runs the tests against multiple environments.
The framework is integrated with Saucelabs.
Creates Html report with the results.
Sends the Html report as an email to a predefined recipients (optional).
Creates log file for each run.
Shows run time statistics in a progress bar (optional).
Configurable framework, all the configurations must be exists in the configuration file.



## Main Components:

### 1- Config file:

This file contains all the configurations that are needed in the framework run time, that includes the list of all environments and all the supported features in the framework.

The relationship between the controller files (discuss later) and configuration file is many to many, you can run controller file against many environments and you can attach one environment to many flows, but you can attach just one environment for one flow.

config.txt file:


/**
*
* Configuration file that contains all parameters needed by the automation framework. 
* 
**/

* build=1.1
* suiteDir=./suite

* progress.bar.enable=true

* email.enable=false
* email.host=smtp.gmail.com
* email.from=harri.automation@gmail.com	
* email.password={password}
* email.to=yaser@harri.com
* email.attach.log=true

* // --------Local Environment----------
* environment=env1
* host.name=localhost
* host.platform=xp
* host.port=4444
* host.protocol=http

* browser.type=FireFox
* browser.version=8
* browser.url=http://www.harri.com/

* webDriver.timeouts.seconds=20
* webDriver.delete.allCookies=true


 // --------Sauce Environment----------
* environment=env2
* host.name=http://{user_name}:7a49ba2b-46ac-475e-b3a7-6af2751ac11c@ondemand.saucelabs.com:80/wd/hub
* host.platform=xp
* host.port=444
* host.protocol=https

* browser.type=firefox
* browser.version=7
* browser.url=http://www.harri.com/

* webDriver.timeouts.seconds=20
* webDriver.delete.allCookies=true

### 2- Controller.xml file:

<flow name='agent login' defect='23' testcaseid='44' env='env2'>

    <clicklink locatortype='linkText'>Agent Login</clicklink>
    <typetext  locatortype='id' locator='email'>agent1-test@quakebill.com</typetext>
    <typetext locatortype='id' locator='passwd'>test123</typetext>
    <clickbutton locatortype='xpath'>//input[@alt='Log In'ampbra;</clickbutton>
    <verifytext positive='true'>FirstName LastName</verifytext>
    <verifytext positive='true'>Log Out</verifytext>
    <verifytext positive='false'>Log In</verifytext>
</flow> 

<flow name='agent logout' defect='23' testcaseid='44' preflow='agent login' env='env2'>

    <clicklink locatortype='linkText'>Log Out</clicklink>
    <verifytext positive='false'>FirstName LastName</verifytext>
    <verifytext positive='false'>Log Out</verifytext>
    <verifytext positive='true'>Log In</verifytext>
</flow>


### 3- Flow:

1. Each flow contains many commands and attributes.

> Commands: XML elements translated to Selenium commands.
Attributes:
Attribute	Description
name	The name of the flow (it must be unique)
defect	The bug id that corresponds to this failure flow
testcaseid	The test case id that corresponds to this flow
env	The environment in the config.txt file that will be the host for this flow
preflow  	Flow name that is a prerequisite for this flow (must be exist in the controller files)
Command:

Each command corresponds to Selenium command.

Types
Command	Description
waitseconds	Forced wait for provided value
clicklink	Click on provided link
clickbutton	Click on provided button
typetext	Type text in text field
navigate	Navigate link
verifytext	Verify text
select	Select value from drop down list
checkbox	Check box
selectradiobutton	Select radio button
verifyelement	Verify element
verifylink	Verify link
Attributes

Attribute	Description

locatortype	Selenium locator type (xpath, id, linkText, partialLinkText, cssSelector, or tagName)
locator	        locator value
positive	This attribute only exists in verify elemnts to indicate if this verification type is positive or negative

## Test Life cycle:

The framework supposes to get independent flows, so one flow failure does not affect the execution of the other flows. The following is the test life cycle:


* `__`...Setup the test...`__`
* `__`Loading the config file`__`
* `__`Initialize an Html report`__`
* `__`Parsing the files`__`
* `__`Execute flow:`__`
*         `__`[Execute prerequisite flow if exists]:`__`
*     `__`Setup environment`__`
*         `__`Execute command:`__`
*         `__`Execute command:`__`
*         `__`Execute command:`__`
*     `__`Clean environment`__`
* `__`.`__`
* `__`.`__`
* `__`Flows`__`
* `__`.`__`
* `__`.`__`
* `__`Execute flow:`__`
*         `__`[Execute prerequisite flow if exists]:`__`
*     `__`Setup environment`__`
*         `__`Execute command:`__`
*         `__`Execute command:`__`
*         `__`Execute command:`__`
*     `__`Clean environment`__`
*  
* `__`Generate the HTML report`__`
* `__`...Tear down the test...`__`

The framework will quit the flow under execution from the first failure because no need to continue the execution, then it will start next flow execution.

## Sauce Integration:

Sauce Labs is a cloud environment that contains many hosted browsers and platforms (http://saucelabs.com/), no need to install all browsers on your machine, just put your configurations in the config file to automate your suite against hosted browsers on Sauce Labs.

Run Your Test On Sauce:

Signup in https://saucelabs.com/
Login with your user name and password.
Get your API Key and user name then add them to config .txt file: host.name=http://[user_name]:7a49ba2b-46ac-475e-b3a7-6af2751ac11c@ondemand.saucelabs.com:80/wd/hub
Set platform name, browser type, and browser version in the config file.
Run your test.


## "Conclusion:

We have a GUI automation framework that gives us a certain level of assurance or confidence for the harri portal, it simulates user behavior to do regression testing and to evaluate the stability of the system. We have a framework that maps a semantic actions (black box tests) onto a programmatic actions to detect GUI errors, and to verify the functionality.

The tester can capture/playback the executed tests since the framework is integrated with "Saucelabs".

We have a good coverage for GUI testing by using a suite of tools under Selenium 2 to scale and distribute scripts across many environments. We have to write more and more test scenarios to make sure that customers and end-users are happy.

Finally, it contains a good try/catch structure to handle the exceptions and failed tests. "