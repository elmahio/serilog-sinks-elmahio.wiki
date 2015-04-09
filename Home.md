**Welcome to the serilog-sinks-elmahio wiki!**

The elmah.io sink for Serilog, logs events to the elmah.io service.

### Changelog

**1.5.8**

* When logging an exception, the sink extract the items of the Data dictionary (on Exception) and sends them to elmah.io as custom variables.
* Serilog properties are extracted and send to elmah.io as custom variables.
* Upgraded to version 2.0.22 of the elmah.io.client package.

**1.5.6**

* Now build upon the elmah.io.client NuGet package. This means that you can now log all Serilog levels to elmah.io and the sink is no longer dependant of ELMAH. Notice that this package now logs all levels as default.