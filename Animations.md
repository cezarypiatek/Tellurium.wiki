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
