##VisualAssertions
During UI Testing there is so much aspects that may indicate that page is not working correctly (according to specification). Some of them may affect test execution (because they are laying on the test scenario path) and some of them may go by unoticed (for example brokem css rules). It's very hard to write complete set of assertion that cover full site. To simplify assertions and cover page in more detailed way VisualAssertion use screenshots to detect page changes.
How does it work? During first test execution VisualAssertion takes screenshot which is marked as pattern. In the nexts test runs VisualAssertion takes screenshots and compare them with pattern screenshots. When there are changes assertion is marked as failed. When page changes intentionaly you can set error screenshot as a new pattern. You can also ignore parts of screenshot during comparision using **Blind regions**. VisualAssertions has a dedicated dashboard to manage screenshot patterns and browse test results. To get more infor about managing  patterns check **VisualAssertions Dashboard** section.

##Quick setup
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

####TeamCity integration
VisualAssertions can automatically detect that test is runnning in TeamCity context and use TeamCityRunnerAdapter.
TeamCityRunnerAdapter use MessageService to report test results (Status of executed test will be available in build log as also on "Test" report tab).
If you defined in build configuration an enviroment variable named **env.MaintainableSelenium_VisualAssertions_Web** with a path do MaintainableSelenium dashboard, VisualAssertion will be able present path to failed test results in the following format

```plaintext
Screenshots are different. Details at http://maintainable-selenium.dashboard.sample.pl:8052/Home/GetTestResultPreview?testSessionId=379379&patternId=300300
```

###Setup screen resolution
TBA

###VisualAssertions Dashboard
VisualAssertions comes with dedicated dashboard for managing screenshot patterns and test results. It's a mvc application fo IIS hosting. Currently dashboard application is published as a Web Deploy package. You can download it from [Releases page](https://github.com/cezarypiatek/MaintainableSelenium/releases)