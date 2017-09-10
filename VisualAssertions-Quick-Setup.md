## Quick setup
VisualAssertios requires a database to store screenshot patterns as also test results. It uses NHibernate as an ORM so it requires NHibernate configuration in tests app.config

```xml
<configuration>
  <configSections>
    <section name="hibernate-configuration" type="NHibernate.Cfg.ConfigurationSectionHandler, NHibernate" />
  </configSections>
  <hibernate-configuration xmlns="urn:nhibernate-configuration-2.2">
    <session-factory>
      <property name="connection.connection_string">Data Source=db.server.lan;Database=MaintainableSelenium;User ID=TestUser;Password=Secret</property>
      <property name="connection.driver_class">NHibernate.Driver.SqlClientDriver</property>
      <property name="connection.provider">NHibernate.Connection.DriverConnectionProvider</property>
      <property name="dialect">NHibernate.Dialect.MsSql2012Dialect</property>
      <property name="show_sql">false</property>
    </session-factory>
  </hibernate-configuration>
```

Before you start any test you should initialize VisualAssertions as follows:
```csharp
AssertView.Init(new VisualAssertionsConfig
{
    BrowserName = "Chrome",
    ProjectName = "Sample Project",
    ScreenshotCategory = "Sample Form",
});
```

After that you should be able to perform visual assertion:
```csharp
//Interact with UI

AssertView.EqualsToPattern(browserCamera, "Before something");

//Interact with UI

AssertView.EqualsToPattern(browserCamera, "After something");
```
**AssertView** contains non-blocking assertions. What does mean? It simply report to VisualAssertions DB test result and continue test execution. It could be treated as some kind of quality gate.
VisualAssertions can be used independently of Selenium framework. It relys on simple **IBrowserCamera** interface. If your are able to provide implementation of **IBrowserCamera** then you could use VisualAssertions with other UI frameworks (ex. UI Automation). To make it easy for testing web application, BrowserAdapter from MaintainableSelenium.MvcForms package implements IBrowserCamera interface.

```csharp
//Initialize MvcPages
var browserAdapterConfig = BrowserAdapterConfig.FromAppConfig(TestContext.CurrentContext.TestDirectory);

//Initialize VisualAssertions
AssertView.Init(new VisualAssertionsConfig
{
	BrowserName = browserAdapterConfig.BrowserType.ToString(),
	ProjectName = "Sample Project",
	ScreenshotCategory = "Sample Form",
	TestOutputWriter = TestContext.Progress.WriteLine,
	ProcessScreenshotsAsynchronously = true
});


//Prepare infrastructure for test
using (var browserAdapter = BrowserAdapter.Create(browserAdapterConfig))
{
	browserAdapter.NavigateTo("TestForms/Index/");
	
	//Compare screenshot with pattern
	AssertView.EqualsToPattern(browserAdapter, "Main page");                
}
```

You can also assert a certain area instead of the whole page. AssertView should be able to take screenshot of PageFragment

```csharp
using (var browserAdapter = BrowserAdapter.Create(browserAdapterConfig))
{
	browserAdapter.NavigateTo("TestForms/Index/");
        var detinationForm = browserAdapter.GetForm<SampleFormViewModel>(FormsIds.TestFormDst);
	//Compare screenshot of the form area
        AssertView.EqualsToPattern(detinationForm, "Destination form");   
}
```