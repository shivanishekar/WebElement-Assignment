1. What method is used to input text in the text field?
->  The sendKeys() method is used to enter text into a text field.
   Example :
   driver.findElement(By.id("username")).sendKeys("Shivani");

2. Write Selenium statements to find an element using different locators
-> Using ID
   driver.findElement(By.id("email"));
-> Using Name
   driver.findElement(By.name("password"));
-> Using CSS Selector 
   driver.findElement(By.cssSelector("#login-button"));
-> Using Xpath
   driver.findElement(By.xpath("//input[@type='text']"));
-> Using Link Text 
   driver.findElement(By.linkText("Sign In"));
-> Using Partial Text
   driver.findElement(By.partialLinkText("Sign"));
