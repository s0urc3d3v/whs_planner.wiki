#Junit Tests
------
1. Create a new class under src/test/java/WHS_planner/
2. Extend test case `public class myTestingClass extends TestCase`
3. Tests are in the form of methods and must start with `test` for example `public void testMyMethod()`
4. Call your class from the test method.  (Optional) You can assertEquals(myMethods, [goal]) to test outputs
5. Click the run button on the sidebar on intellij, if the bar is green after the run, congrats; otherwise it will be red and the test failed

-----
##Example
```java
public class myTestClass extends TestCase {
    public void testMyAddMethod() {
        int x = 5;
        int y = 5;
        add(x,y)
        assertEquals(add(5,5), 10) //Optional
    }
}
```
