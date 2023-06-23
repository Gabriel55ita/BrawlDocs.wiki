## [ID Utils](https://github.com/Gabriel55ita/BrawlDocs/blob/main/Tools/IDUtils.java)

Usage Example: `IDUtils.id2Tag(256);`

Output: `#2PP`

⚠️ **Disclaimer: the original code is made by [Icaro](https://github.com/IsaaSooBarr), I ported it to Java.**
### This tool is now DEPRECATED in favor of the one below

***
## [LongToCodeConverter](https://github.com/Gabriel55ita/BrawlDocs/blob/main/Tools/LongToCodeConverter.java)

Usage Example: 
```java
   LongToCodeConverter l = new LongToCodeConverter();
   l.toId("#2PP"); // returns 1
   l.toCode(0, 1); // returns "#2PP"
```

Usage Example (Team Codes):
```java
   LongToCodeConverter l = new LongToCodeConverter(LongToCodeConverter.TEAM_TAG, LongToCodeConverter.TEAM_CONVERSION_CHARS);
   l.toId("XAA"); // returns 1
   l.toCode(0, 1); // returns "XAA"
```

NOTE: you may need to extract the integers from the long to properly use it