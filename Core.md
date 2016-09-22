# Core API
##[JSON support](https://mvnrepository.com/artifact/com.googlecode.json-simple/json-simple)
**Example:**

```java
    JSON jsonapi = new JSON();
    jsonapi.loadFile("RelativeFilePathInAString");

    //How to get the whole table as a HashMap of Objects
    HashMap<Object, Object> objects = jsonapi.dropJsonDb();

    //How to get a single object
    Object value = jsonapi.readPair("Key / Identifier");

    //CAUTION: Identifiers and Keys may not start with the @ sign as it is used to denote arrays.
    //Writing a pair to the file
    jsonapi.writePair("key / identifier", "dataStoredAsString");

    //Writing an array to the file
    Object[] data = new Object[] {"Stuffs", "More things", 123};
    jsonapi.writeArray("key / identifier", data);

    //Save everything and be able to load a new file with the same JSON object
    jsonapi.unloadFile();
```

**Methods**
* loading and unloading
    * loadFile(String filePath) -> Returns a boolean if successful
    * unloadFile()
* write
    * writePair(String key, String data)
    * writeObject(String key, Object data)
* read
    * readPair(String key)
    * dropJsonDb()

##Event Support
* onStart()
* onPanelChange()
* onTimeChange(long start, long end) (format: 2000 = 20:00)
* onClose()
* onNewItem()
* onDeletion()

##RSS Reader
* getRssFeed() //Note this requires that you write the URL object to the JSON file with key "feedurl"

##Error handler

##Other
* Autosave



