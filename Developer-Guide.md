## Configuration

Adding in the web.config located in C:\inetpub\wwwroot\wss\VirtualDirectories\[SHAREPOINT_SITE]:

[SHAREPOINT_SITE] -> www.mysite.com

``` xml

<configSections>
    <section name="sharePointServices" type="TITcs.SharePoint.SSOM.Services.SharePointServiceSection" />
  </configSections>
   <sharePointServices>
    <services>
      <service assemblyName="[NAME_ASSEMBLY_SHAREPOINT_PROJECT]" />
      <service assemblyName="[NAME_ASSEMBLY_ANOTHER_SHAREPOINT_PROJECT]" />
    </services>
  </sharePointServices>
  <appSettings>
    <add key="CacheDurationInMinutes" value="10"/>
  </appSettings>
  <system.webServer>
    <handlers>
      <add name="HandlerFactory" verb="*" path="*.sps" type="TITcs.SharePoint.SSOM.Services.HandlerFactory"/>
    </handlers>
  </system.webServer>

```
In the **sharePointService** element, change the **assemblyName** property to the assembly name of the sharepoint project.

[NAME_ASSEMBLY_SHAREPOINT_PROJECT] -> MyAssembly.dll
[NAME_ASSEMBLY_ANOTHER_SHAREPOINT_PROJECT] -> AnotherAssembly.dll

## Creating a Service

``` C#

public class MyService : ServiceBase {
  
	[Route]
	public object GetAll() {
	
		var id = Model.id; //Parameter

		//TODO
	
	}
}

```

## Calling the Service

``` javascript
$.ajax({
	url: '/services/myservice.sps/getall',
        data: { id: 1 } /* parameter */
  });
```

## Creating a Entity

``` C#
	public class MyItem : SharePointItem
	{
		[JsonProperty("field")]
		[SharePointField("Field")]
		public string Field { get; set; }

	}
```

## Creating a Repository

``` C#
    [SharePointList("MyList")]
    public class MyRepository: SharePointRepository<Item>
    {
        public MyRepository(SPWeb rootWeb)
            : base(rootWeb)
        {
        }

        public Item GetByTitle(string title)
        {
            var query = string.Format(@"<Where><Eq><FieldRef Name='Title' /><Value Type='Text'>{0}</Value></Eq></Where>", title);

            var result = GetAll(query).FirstOrDefault();

            return result;
        }

        public int Add(string title)
        {
            var fields = new Fields<Item>();

            fields.Add(i => i.Title, title);
            fields.Add(i => i.CriadoPor, new Lookup(22, "Frederico Braun"));

            var id = Insert(fields);

            return id;
        }

        public void Update(int id, string title)
        {
            var fields = new Fields<Item>();

            fields.Add(i => i.Id, 21);
            fields.Add(i => i.Title, title);

            Update(fields);
        }
    }
```

## Calling MyRepository

``` C#
	using (SPSite site = new SPSite("http://sharepoint.site"))
	{
		using (SPWeb web = site.OpenWeb())
		{
			var myRepository = new MyRepository(web);
                    
			var item = myRepository.GetById(1);

			Assert.IsTrue(item != null);
		}
	}
```