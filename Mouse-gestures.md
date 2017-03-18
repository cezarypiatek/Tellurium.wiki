#### Mouse gestures
Currently there is a support for the following mouse actions:

```csharp
void ClickOn(string elementId);
void HoverOn(string elementId);
```
To support interaction which better reflects real user behaviour there are equivalent methods which accepts text within expected element

```csharp
void ClickOnElementWithText(string text);
void ClickOnElementWithPartialText(string text);
void HoverOnElementWithText(string text);
void HoverOnElementWithPartialText(string text);
```
