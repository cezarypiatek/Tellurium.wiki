## Manual installation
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

## Automatic installation  
You can automatically install drivers using **SeleniumDriverInstaller** powershell module. Currently this module is available as [nuget package](https://www.nuget.org/packages/Tellurium.SeleniumDriverInstaller/) and the source could be found [here](https://github.com/cezarypiatek/Tellurium/blob/master/Src/Tools/SeleniumDriverInstaller.psm1). **SeleniumDriverInstaller** downloads webdrivers from theirs official sources (listed in "Manual installation" section)

In order to check available driver's versions invoke the following command from powershell (or Nuget package console)

```powershell
Get-SeleniumWebDriverVersions -Browser Chrome
```
this should result with
```plaintext
Driver Version Platform
------ ------- --------
Chrome 2.30    win32
Chrome 2.30    mac64
Chrome 2.30    linux64
Chrome 2.30    linux32
Chrome 2.29    win32
Chrome 2.29    mac64
Chrome 2.29    linux64
Chrome 2.29    linux32
Chrome 2.28    win32
Chrome 2.28    mac64
Chrome 2.28    linux64
Chrome 2.28    linux32
Chrome 2.27    win32
Chrome 2.27    mac64
```

To install newest version of given driver invoke command 
```powershell
Install-SeleniumWebDriver -Browser Chrome
```
Use *Platform* and *Version* parameters to select particular driver's release

```powershell
Install-SeleniumWebDriver -Browser Chrome -Platform win32 -Version 2.30
```

**Important**: This installer works only with Powershell 5 (and newer). Please inspect $PSVersionTable variable to get info about installed Powershell version.

### Other Sources
You can also download drivers as a nuget packages (WARNING: this packages are not official):

* https://www.nuget.org/packages/Selenium.WebDriver.IEDriver/
* https://www.nuget.org/packages/Selenium.WebDriver.ChromeDriver/
* https://www.nuget.org/packages/Selenium.WebDriver.MicrosoftWebDriver/
* https://www.nuget.org/packages/Selenium.WebDriver.PhantomJS.Xplatform/
* https://www.nuget.org/packages/Selenium.Firefox.WebDriver/
* https://www.nuget.org/packages/Selenium.WebDriver.GeckoDriver.Win64/
* https://www.nuget.org/packages/Selenium.WebDriver.GeckoDriver.Win32/
