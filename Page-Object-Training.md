# Purpose
This code was created to train viewers about how to go from a basic set of tests in a class, to using a page object model.

# Summary
This training was originally derived from Dave Haeffner's 'The Selenium Guidebook', Java Edition. I decided to rewrite the sections about page objects both to train others and to help me solidify my understanding.

This training is made up of 3 parts:
   * Part 1 is a simple set of tests contained in one class with no page objects applied
   * Part 2 is a new set/repeat of the code in part 1, but now it uses page objects
   * Part 3 is a new set/repeat of the code in part 2, but now it has uses a Base Page and shows how to inherit 
     from there using 'extends'

# Part 1 - A simple set of tests

Please refer to the TestLogin class and note:
   * WebDriver is initialized here
   * We set the form locator variable to 'login'
   * Before any tests are run, SetUp will execute:
     - Sets the system property first, with the Firefox (gecko) driver
     - Gets the current directory and location of where the gecko driver is located
     - Initializes the driver to use the Firefox driver
   * We have one test, called 'succeeded'. This test:
     - Uses the driver to navigate to the url
     - Checks that there is a 'login' element on the page
     - Finds the fields for 'username' and 'password' and fills them in, then clicks the 'submit' button
     - Verifies there is a 'success' message
   * We have a second test, called 'failed', which:
     - Uses the driver to navigate to the url **(note the duplicate code from previous test, here and below)**
     - Checks that there is a 'login' element on the page
     - Finds the fields for 'username' and 'password' and fills them in with wrong values, then clicks the 
       'submit' button
     - Verifies a 'failure' message is presented
   * Now, after all test are run we do a 'teardown', which quits the driver and closes the browser.

Proceed to page 2 for the lesson on how to use Page Objects from this example