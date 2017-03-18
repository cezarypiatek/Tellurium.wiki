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
list.First() //access first child
list.Last() //access last child
list.FindItemWithText("Example child") //access child containing text 'Example child'
```

To get number of items use *Count* property.

### Example: Click delete button in second row

```html
<table id="SampleList">
    <tr>
        <td>Item 1</td><td><button>delete</button></td>
    </tr>
    <tr>
        <td>Item 2</td><td><button>delete</button></td>
    </tr>
    <tr>
        <td>Item 3</td><td><button>delete</button></td>
    </tr>
</table>
```

```csharp
var list = browserAdapter.GetListWithId("SampleList");
list[1].ClickOnElementWithText("delete");
```
or

```csharp
var list = browserAdapter.GetListWithId("SampleList");
var item2 = list.FindItemWithText("Item 2");
item2.ClickOnElementWithText("delete");
```
