# Unit Testing Framework

 A unit testing framework is a software tool or library used for creating, organizing, and executing unit tests in software development. It is a fundamental practice in software development where individual components or units of code, such as functions or methods, are tested in isolation to ensure they work correctly and produce the expected output.


Key features of a unit testing framework include:


   * Test Structure: It provides a structure for organizing test cases and test suites, allowing developers to group related tests and execute them together.


*    Assertion Mechanisms: Unit testing frameworks typically offer assertion methods that allow developers to check if the actual output of a unit matches the expected output. If the assertion fails, the test case is considered unsuccessful.


*    Test Execution: The framework can automate the execution of test cases, making it easy to run tests and report the results.


*    Setup and Teardown: It often provides setup and teardown mechanisms, which allow developers to prepare the testing environment before running tests and clean up afterward.


*    Test Reporting: Unit testing frameworks usually generate test reports that summarize the results, making it easy to identify failing tests and assess code coverage.


*    Mocking and Stubs: Some frameworks offer tools for creating and working with mock objects or stubs, which can be especially useful when testing code with dependencies.



# Unit Testing for JavaScript:
	Jest: Jest is a popular testing framework developed by Facebook. It's designed for simplicity and performance. Jest is often used with React applications, but it can be used for any JavaScript code. It includes built-in mocking and assertion features.
Website: https://jestjs.io/
Basic Example of Unit Testing Tool for JavaScript using JEST 

1.	First, we will need to install Jest We can do this using npm (Node Package Manager):

![image](https://github.com/tateyamaorpa/BankON/assets/110929163/9b356b14-0016-451d-bfc5-4a945e9ef639)




2.	Create a JavaScript file with the function we want to test. For this example, let's use the same "add" function as in the previous example:


![image](https://github.com/tateyamaorpa/BankON/assets/110929163/a08489c1-5036-44af-bbb3-8c6cb0c37f65)




3.	Create a test file for function. Jest will look for files with names ending in ".test.js" or ".spec.js" by default. In this test file, we will write our test cases using Jest:

![image](https://github.com/tateyamaorpa/BankON/assets/110929163/6ccb69d9-c723-4ce0-82b6-878a6b5721bf)




4.	Now, we can run the tests using Jest. Open terminal and run:

![image](https://github.com/tateyamaorpa/BankON/assets/110929163/d24dea97-1856-442e-a530-29ac78116aa5)



Jest will discover and run the test cases. If the tests pass, we should see output indicating that the tests passed. If there's a failure, Jest will display details about which test case failed.



[Unit_Testing_Framework.docx](https://github.com/tateyamaorpa/BankON/files/13112053/Unit_Testing_Framework.docx)




 

