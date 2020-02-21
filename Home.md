FrameWork Description - Maven FrameWork with Selenium and Cucumber
* Prerequisite To Set Up Test Automation FrameWork:
	* Set up JDK on your system (JDK 1.8 or the latest version)
	* Install Eclipse
	* Install Cucumber plugin from Eclipse
	* Install Maven
* We have used Maven to manage dependencies through pom.xml.
* Test report captures the screenshot for failed scenarios only
* Test Runner File helps runs the test cases 
* Configuration File has the test data
* For Maintainability, We have used Page Object Model . Helps in maintainability and reusability of test code
* Robustness-> For Robustness, We have used implicit wait in our scripts to avoid environment/server related issues.
 Each Feature has been split into many scenarios.Tagging can be done on feature file to segregate test cases as smoke and regression.
* Custom Error Message will be shown in case of any failure. 
For Eg: If registration is not working , Then error message "User is not registered" will be displayed
* Automation suite will cover below scenario:
1.  Login Scenario
2.  Registration Scenario
3.  Article Scenario
4.  Follow User
5.  My Account
6.  HomePage Scenario

