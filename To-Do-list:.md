1. Create base test and move createDriver, closeDriver methods - Done

** 2. Move baseUrl to environment variables **
** You can just pass it on the command line, as **
** mvn clean test -DmyVariable=someValue **
** https://docs.oracle.com/javase/tutorial/essential/environment/env.html**

3. Create an inner standard and follow it
Answer following together:
do you have individual test packages, packages based on functionality or do you add them to root of `tests` package? 
what is the naming convention for Test classes?
how do you add tests to testng.xml (whole class, whole package or methods)

** package names should be lowercase!!! **

** 4. Remove all working passwords from code (for real folks, github scaning is real)**

5. Add reporting - surefire or allure - Done
preferably allure
https://docs.qameta.io/allure/
https://www.seleniumeasy.com/selenium-tutorials/allure-report-example-with-annotations

6. Set up Jenkins and run tests from there

7. Enhance your tests: validate tests using api responses / data from database 
Be prepared to explain what is the benefit of this move

8. Add clean up actions after tests! 