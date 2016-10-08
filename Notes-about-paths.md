Instead of using "/" or "\" use `File.pathSeparator` in your strings to avoid unintended fileNotFoundFoundExeceptions 

#Resources
```
"src" + File.pathSeparator + "main" + File.pathSeparator + "resources" + File.pathSeparator
```