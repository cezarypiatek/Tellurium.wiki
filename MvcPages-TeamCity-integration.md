When exception occurs during test, Tellurium takes a screenshot of currently opened page and create error report file. Error report contains screenshots and stacktraces as well. When tests are run under TeamCity, Tellurium automatically uploads the screenshots and the report file as the build artifacts. You can add error report as a custom report tab in build configuration

![report tab config](https://github.com/cezarypiatek/Tellurium/raw/master/Doc/Tellurium_TC_report_tab_config.jpg)

For more information about configuring custom report tab in TeamCity please read [Including Third-Party Reports in the Build Results](https://confluence.jetbrains.com/display/TCD10/Including+Third-Party+Reports+in+the+Build+Results)

Since now error report should be available as tab in build result details page
 
![sample report tab](https://github.com/cezarypiatek/Tellurium/raw/master/Doc/Tellurium_TC_report_tab_sample.jpg)




