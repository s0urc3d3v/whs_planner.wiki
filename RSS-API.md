##Example:
```java
    //Create an RSS Object by passing it the URL to the RSS Feed.
    RSS rss = new RSS(new URL("http://waylandstudentpress.com/feed/"));

    //Get the feed
    SyndFeed feed = rss.getRssFeed();

    //Get an individual entry
    SyndEntry entry = (SyndEntry) feed.getEntries().get(0);
 
    //Print out the contents (story) from the first entry
    System.out.println(entry.getContents());
```

##Methods
Constructors:
* RSS(URL feedUrl)

Retrieving:
* getRssFeed() - Returns the feed in a SyndFeed Object

##Useful Documentation / Links

The API for grabbing RSS Feeds and parsing them.

https://rometools.github.io/rome/index.html