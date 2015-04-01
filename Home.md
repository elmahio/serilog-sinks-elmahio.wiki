**Welcome to the serilog-sinks-elmahio wiki!**

The elmah.io sink for Serilog, logs events to the elmah.io service.

### Changelog

**1.5.5**

* Now build upon the elmah.io.client NuGet package. This means that you can now log all Serilog levels to elmah.io and the sink is no longer dependant of ELMAH. Notice that this package now logs all levels as default.