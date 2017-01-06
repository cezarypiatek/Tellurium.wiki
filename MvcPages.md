#MvcPages

MvcPages is an abstraction layer on selenium driver that provides strongly typed helpers to interact with pages created with ASP.NET MVC framework. In ASP.NET MVC every form is connected with given ViewModel (or DTO, nomenclature doesn't matter). To get hight level of maintanance of views, strongly typed helpers should be used to render forms (**Html.EditorFor**, **Html.InputTextFor** etc). It's also a good practice to assign each form a unique id. It's eassiest then to create contextual styles and scripts as also spots all places related to given form.

The idea behind MvcPages is to used the same set of good practices from creating mantainable forms to create maintainable UI tests.

###Quick setup
1. Create UnitTest project.
2. Add reference to your Web project.
3. Add reference to your favourite test freamework (NUnit, XUnit, MSTest etc.).
4. Install MaintainableSelenium.MvcPages package from nuget
5. Create BrowserAdapterConfig. You can create BrowserAdapterConfig explicetely or from **mantainableSeleniumConfiguration** section in app.config.
6. Create BrowserAdapter using configuration.
7. Perform UI interaction using BrowserAdapter instance.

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
```cs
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

####Navigation
In order to open given page in browser use **NavigateTo** function and pass an Expression which represents given controller's action

```cs
private static void OpenDocumentsList(IBrowserAdapter browser)
{
	browser.NavigateTo<DocumentsController>(c => c.Index());
}
```

#### Sample interaction with form

```cs
var loginForm = browser.GetForm<LoginUserDTO>(AuthenticationUIElementIds.AuthenticationForm);
loginForm.SetFieldValue(x => x.Login, "John Doe");
loginForm.SetFieldValue(x => x.Password, "secret");
loginForm.ClickOnElementWithText("Sign in");
```

Where **LoginUserDTO** is a model connected with your form.
**AuthenticationUIElementsIds.AuthenticationForm** const holds string with form id. Always use strings to represents field values and label to locate buttons in order to better reflects real user interaction with a page.

####Handling different types of form inputs
In order to hadnle different types of form inputs MvcForms introduces notion of Input Adapters.
Each type of input has its own input adapter. Input adapter is nothing more than implementation of **IFormInputAdapter** interface. MvcForms provides out of the box the following input adapters:
- TextFormInputAdapter
- SelectFormInputAdapter
- RadioFormInputAdapter
- CheckboxFormInputAdapter
- HiddenFormInputAdapter

If you have custom types of inputs on your page you can create own input adapter to handle this type of input. You have create class that implements IFormInputAdapter interface with custom logic coresponding to your input type and register your input adapter. In order to register your input adapter you have to add an instence of your input adapter into **InputAdapters** collection in **BrowserAdapterConfig**

~~~cs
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

~~~

####Set Retries
Sometime Selenium failed trying to set field value. To mitigate this nondeterministic failures MvcForms try to detect that situation on retry set field value. To be able to that input adapter must meet the folowing requirements:
- Return **true** value from **SupportSetRetry()** method
- Provide full implementation of **GetValue(IWebElement webElement)** method (should return the same value as he receive in **SetValue(IWebElement webElement, string value)** method.

By default MvcForms try to set field value three times. If it failed it throws **UnableToSetFieldValueException**. You can change the number of tries by setting **NumberOfInputSetRetries** property on  **BrowserAdapterConfig** (0 means that there will be no retries and the exception will not be throw if it fails)

####Wait for field value change
In order to wait for field value change use **FieldValueWatcher**

```cs
//Start observing field value
var grossValueWatcher = sampleForm.GetFieldValueWatcher(x => x.Price.PerUnitGross);

//Interact with page
createObjectForm.SetFieldValue(x => x.Price.PerUnitNett, "23000", AfterFieldValueSet.Blur);

//Wait until field 'Price.PerUnitGross' change
grossValueWatcher.WaitForValueChange();
```

####Wait for content change
If you want to wait for some DOM mutation (ex. replace or modification of content made by js/ajax) you can use a dedicated watcher that observes DOM changes. 

```cs
private static void TestListFilter(IBrowserAdapter browser)
{
    //Create a changeWatcher and start observing
    var listWatcher = browser.WatchForContentChange(SampleListUIElementsIds.List);
    
    //Interact with page
    var listFilterForm = browser.GetForm<ListFilterVM>(SampleListUIElementsIds.Filter);
    listFilterForm.SetFieldValue(x => x.Name, "test");
    listFilterForm.ClickOnElementWithText("Search");
    
    //Wait untilt DOM change
    listWatcher.WaitForChange();
}
```