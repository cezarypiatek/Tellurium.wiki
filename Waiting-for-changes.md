#### Wait for content change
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

If given action can cause a page reload you can use **ReloadPageWith** method

```csharp
private static void TestListFilter(IBrowserAdapter browser)
{
    //Interact with page
    var listFilterForm = browser.GetForm<ListFilterVM>(SampleListUIElementsIds.Filter);
    listFilterForm.SetFieldValue(x => x.Name, "test");

    //Perform action and wait until page will reload
    browser.ReloadPageWith(() => listFilterForm.ClickOnElementWithText("Search"));
}
```
