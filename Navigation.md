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