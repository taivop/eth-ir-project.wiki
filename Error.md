```
> run
[info] Running main.scala.Main 
Number of files in zips = 3611
[Fatal Error] :1:1: Content is not allowed in prolog.
[error] (run-main-5) org.xml.sax.SAXParseException; lineNumber: 1; columnNumber: 1; Content is not allowed in prolog.
org.xml.sax.SAXParseException; lineNumber: 1; columnNumber: 1; Content is not allowed in prolog.
	at com.sun.org.apache.xerces.internal.parsers.DOMParser.parse(DOMParser.java:257)
	at com.sun.org.apache.xerces.internal.jaxp.DocumentBuilderImpl.parse(DocumentBuilderImpl.java:348)
	at javax.xml.parsers.DocumentBuilder.parse(DocumentBuilder.java:121)
	at ch.ethz.dal.tinyir.processing.XMLDocument.<init>(XMLDocument.scala:24)
	at ch.ethz.dal.tinyir.processing.TipsterParse.<init>(TipsterParse.scala:11)
	at ch.ethz.dal.tinyir.io.TipsterStream$$anonfun$stream$1.apply(TipsterStream.scala:9)
	at ch.ethz.dal.tinyir.io.TipsterStream$$anonfun$stream$1.apply(TipsterStream.scala:9)
	at scala.collection.immutable.Stream.map(Stream.scala:376)
	at ch.ethz.dal.tinyir.io.TipsterStream.stream(TipsterStream.scala:9)
	at main.scala.Main$.testStream(Main.scala:19)
	at main.scala.Main$.main(Main.scala:33)
	at main.scala.Main.main(Main.scala)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:497)
[trace] Stack trace suppressed: run last compile:run for the full output.
java.lang.RuntimeException: Nonzero exit code: 1
	at scala.sys.package$.error(package.scala:27)
[trace] Stack trace suppressed: run last compile:run for the full output.
[error] (compile:run) Nonzero exit code: 1
[error] Total time: 0 s, completed Nov 21, 2015 5:17:08 PM
```