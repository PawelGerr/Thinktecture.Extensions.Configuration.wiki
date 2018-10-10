The configuration files are being parsed according to [MSDN: Configuration file schema for the .NET Framework](https://docs.microsoft.com/en-us/dotnet/framework/configure-apps/file-schema/index)

## Limitations
* *Web.config-inheritance* is not supported. For more information see: [ASP.NET Configuration File Hierarchy and Inheritance](https://msdn.microsoft.com/en-us/library/ms178685.aspx?f=255&MSPPError=-2147217396)

## Supported elements

* [appSettings](#appsettings)

### appSettings
* `add`
```
<configuration>
   <appSettings>
      <add key="Key1" value="Value1" />
   </appSettings>
</configuration>

=> is translated to "appSettings:Key1" = "Value1"
```

* `remove`
```
<configuration>
   <appSettings>
      <add key="Key1" value="Value1" />
      <remove key="Key1" />
   </appSettings>
</configuration>

=> removes the value for "appSettings:Key1"
```

* `clear`
```
<configuration>
   <appSettings>
      <add key=""Key1"" value=""Value1"" />
      <clear />
   </appSettings>
</configuration>

=> removes all previously set appSettings, i.e. "appSettings:Key1"
```