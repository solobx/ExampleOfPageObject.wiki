# Part 3 - Extending out from BasePage

As we saw in the previous examples we have additional code that might be used by other pages, so we want to make them more globally accessible.

   * First, we create a 'BasePage' class under src>test>java>pageobjects
     - We would create the WebDriver variable 'driver' here, and place it in the constructor to use this value (as we will discuss below, the child class has a constructor that uses the 'super' keyword to refer to this and set the drier for the subclass there)
     - We have a method called 'visit' which accepts the URL value
     - We have a WebElement type method called 'find' which takes the locator that is passed to it and returns the location
     - We have a 'click' method which takes a locator, finds it, and clicks on it
     - We have a 'type' method which finds the element, takes a string, and puts it into the field, using sendkeys
     - And finally, we have the Boolean 'isDisplayed' method which uses a locator passed to it to verify that it is Displayed
_Note: all of these existed earlier in the Login page object. We have now made it so any classes that extend this base page can use these. Again, these might want to be pulled out to their own global components._

   * Next we have the 'LoginExtendingBasePage which is a page that extends the base page created above. (it is the child page to the BasePage)
     - It still contains the elements for that particular page (login page) we started with; as variables
     - The constructor uses a keyword 'super' to set the driver per the parent base page, while also navigating to the URL and verifying you are on the correct page. _Note: it is using methods from the parent class: 'visit' and 'isDisplayed'._ _Also Note: you dont have to import the parent basepage. It is inheriting these._
     - We still have the 'with', 'successMessagePresent', and 'failureMessagePresent' methods
     - Because we are using inheritance the test class 'TestExtendingBasePage' doesn't need to import the basepage. It just instantiates the login page.