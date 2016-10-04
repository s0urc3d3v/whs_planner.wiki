#Autosave API
To implement autosave to your code segment you must first extend the `AutoSave` class and override the `save()` method with the save functionality that you want. 
-----
#Example
```java
class exampleClassThatNeedsToHaveAutosave extends AutoSave { //Extend autosave in your class header
    public exampleClassThatNeedsToHaveAutosave(long tickRate){
        super(tickRate);
    }
    @Override
    public void save(){
        IO.yourSaveMethod() //Your save code goes here     
    }
}
```