Download Selenium driver for your browser:
* Firefox
	
	Selenium 2.X supports Firefox out of the box. You don't need to download anything. 
        For Selenium 3.X use Geckodriver
        https://github.com/mozilla/geckodriver/releases
* Chrome
	
	http://chromedriver.storage.googleapis.com/index.html
* InternetExplorer
	
	http://selenium-release.storage.googleapis.com/index.html
* Opera
	
	https://github.com/operasoftware/operachromiumdriver/releases
* PhantomJS
	
	http://phantomjs.org/download.html
	PhantomJS containst embeded selenium driver (GhostDriver)
* Edge
	
	https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/#downloads

  
You can automatically download driver using **Install-SeleniumWebDriver** command from Nuget package console
```powershell
  	Install-SeleniumWebDriver -Browser Chrome
```
You can also download drivers as a nuget packages (WARNING: this packages are not official):

* https://www.nuget.org/packages/Selenium.WebDriver.IEDriver/
* https://www.nuget.org/packages/Selenium.WebDriver.ChromeDriver/
* https://www.nuget.org/packages/Selenium.WebDriver.MicrosoftWebDriver/
* https://www.nuget.org/packages/Selenium.WebDriver.PhantomJS.Xplatform/
* https://www.nuget.org/packages/Selenium.Firefox.WebDriver/
* https://www.nuget.org/packages/Selenium.WebDriver.GeckoDriver.Win64/
* https://www.nuget.org/packages/Selenium.WebDriver.GeckoDriver.Win32/
