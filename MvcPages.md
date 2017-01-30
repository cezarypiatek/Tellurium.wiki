#MvcPages

MvcPages is an abstraction layer on selenium driver that provides strongly typed helpers to interact with pages created with ASP.NET MVC framework. In ASP.NET MVC every form is connected with given ViewModel (or DTO, nomenclature doesn't matter). To get hight level of maintanance of views, strongly typed helpers should be used to render forms (**Html.EditorFor**, **Html.InputTextFor** etc). It's also a good practice to assign each form a unique id. It's eassiest then to create contextual styles and scripts as also spots all places related to given form.

The idea behind MvcPages is to used the same set of good practices from creating mantainable forms to create maintainable UI tests.

###Quick setup
1. Create UnitTest project.
2. Add reference to your Web project.
3. Add reference to your favourite test freamework (NUnit, XUnit, MSTest etc.).
4. Install MaintainableSelenium.MvcPages from Nuget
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
  ```ps
  	Install-SeleniumWebDriver -Browser Chrome
```
6. Create BrowserAdapterConfig. You can create BrowserAdapterConfig explicitly or from **mantainableSeleniumConfiguration** section in app.config.
7. Create BrowserAdapter using configuration.
8. Perform UI interaction using BrowserAdapter instance.

Sample configuration in app.config

```xml
<configuration>
  <configSections>
    <section name="maintainableSeleniumConfiguration"
    type="MaintainableSelenium.MvcPages.MantainableSeleniumConfigurationSection, MaintainableSelenium.MvcPages"/>
  </configSections>
  <maintainableSeleniumConfiguration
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

####Navigation
In order to open given page in browser use **NavigateTo** function and pass an Expression which represents given controller's action

```csharp
private static void OpenDocumentsList(IBrowserAdapter browser)
{
	browser.NavigateTo<DocumentsController>(c => c.Index());
}
```

You can also reload current page
```csharp
browser.RefreshPage();
```

####Mouse gestures
Currently there is a support for the following mouse actions:

```csharp
void ClickOn(string elementId);
void HoverOn(string elementId);
```
To support interaction which better reflects real user behaviour there are equivalent methods which accepts text within expected element

```csharp
void ClickOnElementWithText(string text);
void HoverOnElementWithText(string text);
```


#### Interaction with form
In ASP.NET MVC each form is associated with given ViewModel (or DTO). To interact with form you have to get form reference using **GetForm** ** method. Sample interaction with form can be perform as follows:

```csharp
var loginForm = browser.GetForm<LoginUserDTO>(AuthenticationUIElementsIds.AuthenticationForm);
loginForm.SetFieldValue(x => x.Login, "John Doe");
loginForm.SetFieldValue(x => x.Password, "secret");
loginForm.ClickOnElementWithText("Sign in");
```

Where **LoginUserDTO** is a model connected with your form.
**AuthenticationUIElementsIds.AuthenticationForm** const holds string with form id. 

####Handling different types of form inputs
In order to hadnle different types of form inputs MvcForms introduces notion of Input Adapters.
Each type of input has its own input adapter. Input adapter is nothing more than implementation of **IFormInputAdapter** interface. MvcForms provides out of the box the following input adapters:
- TextFormInputAdapter
- SelectFormInputAdapter
- RadioFormInputAdapter
- CheckboxFormInputAdapter
- HiddenFormInputAdapter

If you have custom types of inputs on your page you can create own input adapter to handle this type of input. You have create class that implements IFormInputAdapter interface with custom logic coresponding to your input type and register your input adapter. In order to register your input adapter you have to add an instence of your input adapter into **InputAdapters** collection in **BrowserAdapterConfig**

```csharp
var browserAdapterConfig = new BrowserAdapterConfig()
{
    InputAdapters = new List<IFormInputAdapter>()
    {
        new CustomInputAdapter(),
        new TextFormInputAdapter(),
        new SelectFormInputAdapter(),
        new CheckboxFormInputAdapter(),
        new RadioFormInputAdapter(),
        new HiddenFormInputAdapter()
    };
};

using (var browser = BrowserAdapter.Create(browserAdapterConfig))
{
	//Here you can perform your tests with custom input adapter
}

```

####Set Retries
Sometimes Selenium failed trying to set field value. To mitigate this nondeterministic failures MvcForms try to detect that situation on retry set field value. To be able to that input adapter must meet the folowing requirements:
- Return **true** value from **SupportSetRetry()** method
- Provide full implementation of **GetValue(IWebElement webElement)** method (should return the same value as he receive in **SetValue(IWebElement webElement, string value)** method.

By default MvcForms try to set field value three times. If it failed it throws **UnableToSetFieldValueException**. You can change the number of tries by setting **NumberOfInputSetRetries** property on  **BrowserAdapterConfig** (0 means that there will be no retries and the exception will not be throw if it fails)

####Wait for field value change
In order to wait for field value change use **FieldValueWatcher**

```csharp
//Start observing field value
var amountGrossWatcher = sampleForm.GetFieldValueWatcher(x => x.AmountGross);

//Interact with page
sampleForm.SetFieldValue(x => x.AmountNett, "23000", AfterFieldValueSet.Blur);

//Wait until field 'AmountGross' change
amountGrossWatcher.WaitForValueChange();
```
You can also use a shorthand version as follows:

```csharp
sampleForm.AffectValueWith(x => x.AmountGross, () => sampleForm.SetFieldValue(x => x.AmountNett, "23000", AfterFieldValueSet.Blur);
```

####Wait for content change
If you want to wait for some DOM mutation (ex. replace or modification of content made by js/ajax) you can use a dedicated watcher that observes DOM changes. 

```csharp
private static void TestListFilter(IBrowserAdapter browser)
{    
    //Interact with page
    var listFilterForm = browser.GetForm<ListFilterVM>(SampleListUIElementsIds.Filter);
    listFilterForm.SetFieldValue(x => x.Name, "test");
 
    //Create a changeWatcher and start observing
    var listWatcher = browser.WatchForContentChange(SampleListUIElementsIds.List);
 	
    //Perform action that should have impact on element with id SampleListUIElementsIds.List
    listFilterForm.ClickOnElementWithText("Search");
    
    //Wait untilt DOM change
    listWatcher.WaitForChange();
}
```

Instead of creating watcher and awaiting each time you can use **AffectElementWith** method which represents pattern StartObserving-Perform-WaitForChange

```csharp
private static void TestListFilter(IBrowserAdapter browser)
{
    //Interact with page
    var listFilterForm = browser.GetForm<ListFilterVM>(SampleListUIElementsIds.Filter);
    listFilterForm.SetFieldValue(x => x.Name, "test");

 	//Perform action and wait until given element will change
 	browser.AffectElementWith(SampleListUIElementsIds.List, () => listFilterForm.ClickOnElementWithText("Search");)
}
```

###Animations
Sometimes animated elements may affect test stability (as also slow down test execution). You can turn off and on animations with **DisableAnimations()** and **EnableAnimations()** methods.

```csharp
private static void TestAnimatedPage(IBrowserAdapter browser)
{
    //Turn off animations
    browser.DisableAnimations()
    
    //Perform interaction with page

    //Restore animations
    browser.EnableAnimations()
}
```
It impacts only currently opened website and stop working when you navigate (implicitly or explicitly) to another page. Currently these methods can control JQuery and CSS animations.

###Screenshots
TBA 