# Developer Guide

## Configuration

Adding in the web.config located in C:\inetpub\wwwroot\wss\VirtualDirectories\[SHAREPOINT_SITE]:

[SHAREPOINT_SITE] -> www.mysite.com

``` xml

<configSections>
    <sectionGroup name="sharePointService">
      <section name="service" type="TITcs.SharePoint.SSOM.Services.SharePointServiceSection"/>
    </sectionGroup>
  </configSections>
  <sharePointService>
    <service assemblyName="[NAME_ASSEMBLY_SHAREPOINT_PROJECT]" />
  </sharePointService>
  <appSettings>
    <add key="CacheDurationInMinutes" value="10"/>
  </appSettings>
  <system.webServer>
    <handlers>
      <add name="HandlerFactory" verb="*" path="*.sps" type="TITcs.SharePoint.SSOM.Services.HandlerFactory"/>
    </handlers>
  </system.webServer>

```
In **sharePointService** element, change the **assemblyName** property to the assembly name sharepoint project.

[NAME_ASSEMBLY_SHAREPOINT_PROJECT] -> myassembly.dll
