#### Debugging

To assist in debugging the administrator can

*   Enable logging in the web.config: using the **LogEventsToFile** settings. If this is set on, then an XML file will be dropped in the  specified logging folder.  
    **REMEMBER** if you enable this feature files will be created in the dump folder which you will need to manually delete.
*   If the service is not called, use the diagnostic suggestions in the [references section of this document](https://tfsalertsdsl.codeplex.com/documentation) to look for subscription errors in the TFS SQL tables. But check first the URL is correct, it is easy to make a typo.
*   All other debugging is handled via [nLog](http://nlog-project.org/), so the options are varied. Probably the best debugging options are
    *   view the Debug Trace output. You can attach a Visual Studio debugger; but the best way to do this on a production environment is run the SysInternals [DebugView](http://technet.microsoft.com/en-gb/sysinternals/bb896647.aspx) (note that this needs to be ‘run as administrator’ to see all log information for all processes).
    *   sends errors to the Windows event log (see [https://tfsalertsdsl.codeplex.com/releases/view/126004](https://tfsalertsdsl.codeplex.com/releases/view/126004))
    *   sends logging to a file

> The following nLog.config file provides examples of logging options. Any nLog targets can be used as needed

```<font color="#008000"><?xml version="1.0" encoding="utf-8" ?>  </font><nlog xmlns=[http://www.nlog-project.org/schemas/NLog.xsd](http://www.nlog-project.org/schemas/NLog.xsd) xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">  
> <font color="#008000"><!-- See</font> [<font color="#008000">http://nlog-project.org/wiki/Configuration_file</font>](http://nlog-project.org/wiki/Configuration_file) <font color="#008000">for information on customizing logging rules and outputs.—></font><targets>  
> <font color="#008000"><!-- add your targets here –>  
> <!--<target xsi:type="File" name="f" fileName="${basedir}app_data\logs\${shortdate}.log" layout="${longdate} ${uppercase:${level}} ${message}" />—>  
> </font><target xsi:type="OutputDebugString" name="d" layout="${longdate} ${uppercase:${level}} ${message}" />  
> <font color="#008000"><!-- Need to make sure the source is created, this can be via an MSI or command line tool http://msdn.microsoft.com/en-us/library/2awhba7a.aspx –>  
> </font><target xsi:type="EventLog"name="e" layout="${longdate} ${uppercase:${level}} ${message}" source="TfsAlertProcessor" eventId="1" log="Application" />  
> </targets>  
> <rules>
> <font color="#008000"><!-- add your logging rules here –>  
> </font><logger name="*" minlevel="Trace" writeTo="d" />  
> <logger name="*" minlevel="Error" writeTo="e" />  
> <font color="#008000"><!--<logger name="*" minlevel="Trace" writeTo="f" />—>  
> </font></rules>  
> </nlog></pre>

> Note that for logging to the event log to work, the event source must be manually created. A tool to do this is provided on this site as the download [https://tfsalertsdsl.codeplex.com/releases/view/126004](https://tfsalertsdsl.codeplex.com/releases/view/126004) . More details on creating event sources can be found on MSDN at [http://msdn.microsoft.com/en-us/library/2awhba7a.aspx](http://msdn.microsoft.com/en-us/library/2awhba7a.aspx)
