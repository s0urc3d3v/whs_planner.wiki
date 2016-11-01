The WebDriver API makes using the PhantomJSDriver easier.

```java
//Make a webdriver
WebDriver webdriver = new WebDriver();
//If you need a capability you can add it like this.
webdriver.addCapability("takesScreenshot", true);
//Setup the driver and make sure that it worked
if(webdriver.setup()) {
   //Then you can use the driver like a normal selenium web driver
   webdriver.driver.findElements(By.className("ClassNameStuff")).get(0).getText();
} else {
   System.out.println("WebDriver failed to setup!");
}
//Kill the driver at the end
webdriver.close();
```