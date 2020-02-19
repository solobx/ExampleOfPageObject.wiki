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

**Proceed to page 2 for the lesson on how to use Page Objects from this example**