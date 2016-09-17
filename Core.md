##JSON Support with [json-simple](https://mvnrepository.com/artifact/com.googlecode.json-simple/json-simple)
**JSON Key values can't use the @ sign as the first character.**
* write
    * writePair(String key, String data)
    * writeObject(String key, Object data)
* read
    * readPair(String key)
    * readArray(String key)
* Other
    * dropDatabase()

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



