#Autosave API

1. Extend Core/AutoSave
2. override save()
3. call AutoSaveObj.start(int interval) //(int interval) -> How frequantly to save

# Example
```java
public class ThingThatNeedsToSave extends AutoSave(){
    @override
    public void save() {
        //Your save code goes here!  Call the JSON API, etc
    }
    public void myMethod(){
    //Code
    start(200); //This STARTS the autosave and will run whatever you have in your overriden save() every 200  seconds.  The time can be whatever you want.
    }
```