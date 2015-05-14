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

# 1- Config file:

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
* email.password=yaser123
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


* // --------Sauce Environment----------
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

# 2- Controller.xml file:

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