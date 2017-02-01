### Interaction with form
In ASP.NET MVC each form is associated with given ViewModel (or DTO). To interact with form you have to get form reference using **GetForm** method. Sample interaction with form can be perform as follows:

```csharp
var loginForm = browser.GetForm<LoginUserDTO>(AuthenticationUIElementsIds.AuthenticationForm);
loginForm.SetFieldValue(x => x.Login, "John Doe");
loginForm.SetFieldValue(x => x.Password, "secret");
loginForm.ClickOnElementWithText("Sign in");
```

Where **LoginUserDTO** is a model connected with your form.
**AuthenticationUIElementsIds.AuthenticationForm** const holds string with form id. 

###Handling different types of form inputs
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

###Set Retries
Sometimes Selenium failed trying to set field value. To mitigate this non-deterministic failures MvcForms tries to detect that situation and retries set field value. To be able to do that input adapter must meet the following requirements:
- Return **true** value from **SupportSetRetry()** method
- Provide full implementation of **GetValue(IWebElement webElement)** method (should return the same value as he receive in **SetValue(IWebElement webElement, string value)** method.

By default MvcForms tries to set field value three times. If it failed it throws **UnableToSetFieldValueException**. You can change the number of tries by setting **NumberOfInputSetRetries** property on  **BrowserAdapterConfig** (0 means that there will be no retries and the exception will not be throw if it fails)

###Wait for field value change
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