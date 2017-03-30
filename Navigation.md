#### Navigation
First of all you have to define application root url in **BrowserAdapterConfig**

```csharp
var browserAdapterConfig = new BrowserAdapterConfig()
{
    PageUrl = "http://my.website.lan:5000"
};
```

or using configuration file:
```xml
<telluriumConfiguration pageUrl="http://my.website.lan:5000" />
```

In order to open given page in browser use **NavigateTo** function 

```csharp
private static void OpenDocumentsList(IBrowserAdapter browser)
{
	browser.NavigateTo("/Documents/Index");
}
```
For ASP.NET MVC project you can use strongly typed overload which accepts Expression representing given controller's action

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