```csharp
[TestCase(BrowserType.Chrome)]
[TestCase(BrowserType.ChromeHeadless)]
[TestCase(BrowserType.Firefox)]
[TestCase(BrowserType.FirefoxGecko)]
[TestCase(BrowserType.FirefoxGeckoHeadless)]
public void should_be_able_to_download_file(BrowserType browserType)
{
    var browserAdapterConfig = new BrowserAdapterConfig()
    {
        BrowserType = browserType,
        SeleniumDriversPath = Path.Combine(TestContext.CurrentContext.TestDirectory, "Drivers"),
        PageUrl = "http://localhost:51767",
    };

    using (var browser = BrowserAdapter.Create(browserAdapterConfig))
    {
        browser.NavigateTo<HomeController>(c => c.Index());
        browser.DownloadFileWith(()=> browser.ClickOnElementWithText("Download manual"), filePath =>
        {
            Assert.IsNotNull(filePath);
            Assert.True(File.Exists(filePath));
        }); 
                
        browser.DownloadFileWith(()=> browser.ClickOnElementWithText("Download Large"), filePath =>
        {
            Assert.IsNotNull(filePath);
            Assert.True(File.Exists(filePath));
        });
    }
}
```