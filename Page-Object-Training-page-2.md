# Part 2 - Extract the page objects
In the spirit of the 'DRY Principle' (Don't Repeat Yourself), we need to reduce the duplicate code found on the original tests by using Page Objects.

Please refer to the 'Login' class found under the src>test>java>pageobjects package.

   * As you look at this class you can see we:
     - Moved the initialization for the WebDriver under this class
     - Put all of the form locators and values as variables here
     - Created a constructor for the page which:
        * Accepts the driver as a parameter
        * Says to assign the value received as this driver going forward
        * Navigates to the URL **(saving two lines of code from previous example)**
        * Verifies the right page exists **(saves 2 more lines of code)**
     - Created a method called 'with' which takes in the username and password
        * Finds the elements on the page for them and enters them in the fields and clicks submit
     - Created a Boolean method to check if you get a success message
     - Created a Boolean method to check if you get a failure message **(maybe good candidate for future global **
        **component)**
   * As you look at the TestLoginUsingPageObjects class found under src>test>java>tests you can see how clean the 
      code now looks:
     - First, we instantiate the WebDriver as driver
     - Next, we instantiate the Login page we created above as login
     - We still have the 'Before' section to run before everything is run. **(Another thing to think about for the future since this is probably done with a lot of test classes)**
        * We have the setup where we: 
          - Set the driver to use the Firefox Driver (Since we may not always want to use Firefox, maybe another thing to extract out to a global setting)
          * We initialize the driver and send that to the Login constructor. **(Remember the constructor will initialize the driver, navigate to the URL, and make sure you are on the right page)**
