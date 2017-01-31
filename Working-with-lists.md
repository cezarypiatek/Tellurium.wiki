To simplify working with list there is a special wrapper called **WebList**. A list could be any html element which has collection of items (for example *ul* with *li* elements, *table* with *tr*, or even *div* with directly nested inner *div*s.

To create WebList wrapper from element with given id use code as follows

```csharp
var list = browserAdapter.GetListWithId("SampleList");
```

You can also convert an existing element (IPageFragment) to list using *ToWebList()* method.

When you have WebList instance, you can access items using indexer notation


```csharp
list[1] //access second child
```

or one of special methods
```csharp
list.first() //access first child
list.last() //access last child
list.FindItemWithText("Example child") //access child containing text 'Example child'
```

To get number of items use *Count* property.

