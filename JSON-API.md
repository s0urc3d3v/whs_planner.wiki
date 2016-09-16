# JSON API

## Usage
JSON jsonApi = new JSON();

### Methods
* writePair()
* writeArray()
* updateFile()
* readObject()
* readArray()
* readPair()

## Notes
* Call updateFile() after calling a write*() method
* Do not store a key that starts with the @ sign
* When you call a read*() you will need to cast to the type[] stored as it is stored as an Object[]

