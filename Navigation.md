#### Navigation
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