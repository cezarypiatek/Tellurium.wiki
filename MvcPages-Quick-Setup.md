### Quick setup
1. Create UnitTest project.
2. Add reference to your Web project.
3. Add reference to your favourite test freamework (NUnit, XUnit, MSTest etc.).
4. Install Tellurium.MvcPages from Nuget
5. Download Selenium driver for your browser
	* Firefox
	  Selenium support Firefox out of the box. You don't need to download anything.
    * Chrome
   	  http://chromedriver.storage.googleapis.com/index.html
    * InternetExplorer
      http://selenium-release.storage.googleapis.com/index.html
    * Opera
  	  https://github.com/operasoftware/operachromiumdriver/releases
    * PhantomJS
      http://phantomjs.org/download.html
      PhantomJS containst embeded selenium driver (GhostDriver)
    * Edge
      https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/#downloads
  
  You can automatically download driver using **Install-SeleniumWebDriver** command from Nuget package console
```powershell
  	Install-SeleniumWebDriver -Browser Chrome
```
You can also download drivers as a nuget packages:

* https://www.nuget.org/packages/Selenium.WebDriver.IEDriver/
* https://www.nuget.org/packages/Selenium.WebDriver.ChromeDriver/
* https://www.nuget.org/packages/Selenium.WebDriver.MicrosoftWebDriver/
* https://www.nuget.org/packages/Selenium.WebDriver.PhantomJS.Xplatform/
* https://www.nuget.org/packages/Selenium.Firefox.WebDriver/
* https://www.nuget.org/packages/Selenium.WebDriver.GeckoDriver.Win64/
* https://www.nuget.org/packages/Selenium.WebDriver.GeckoDriver.Win32/

6. Create BrowserAdapterConfig. You can create BrowserAdapterConfig explicitly or from **telluriumConfiguration** section in app.config.
7. Create BrowserAdapter using configuration.
8. Perform UI interaction using BrowserAdapter instance.

Sample configuration in app.config

```xml
<configuration>
  <configSections>
    <section name="telluriumConfiguration" 
             type="Tellurium.MvcPages.Configuration.TelluriumConfigurationSection, Tellurium.MvcPages" />
  </configSections>
  <telluriumConfiguration
    browser="Chrome"
    driversPath="Drivers"
    pageUrl="http://localhost:51767"
    errorScreenshotsPath="c:\selenium\"
    />
</configuration>
```

Sample test with NUnit
```csharp
[TestFixture]
public class SampleFormTest
{
    [Test]
    public void should_be_able_to_run_test_with_configuration_from_file()
    {
    	var testExecutionPath = TestContext.CurrentContext.TestDirectory;
        var browserAdapterConfig = BrowserAdapterConfig.FromAppConfig(testExecutionPath);
        using (var browser = BrowserAdapter.Create(browserAdapterConfig))
        {
            //Perform test
        }
    }
}
```

If you want to automatically save screenshot when exception occures use **BrowserAdapter.Execute** method to perform your  page interaction code

```csharp
[TestFixture]
public class SampleFormTest
{
    [Test]
    public void should_be_able_to_run_test_with_configuration_from_file()
    {
    	var testExecutionPath = TestContext.CurrentContext.TestDirectory;
        var browserAdapterConfig = BrowserAdapterConfig.FromAppConfig(testExecutionPath);
        BrowserAdapter.Execute(browserAdapterConfig, (browserAdapter) => {
        	    //Perform test
        });
    }
}
```