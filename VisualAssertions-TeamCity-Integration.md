####TeamCity integration
VisualAssertions can automatically detect that test is runnning in TeamCity context and use TeamCityRunnerAdapter.
TeamCityRunnerAdapter use MessageService to report test results (Status of executed test will be available in build log as also on "Test" report tab).
If you defined in build configuration an enviroment variable named **env.MaintainableSelenium_VisualAssertions_Web** with a path do MaintainableSelenium dashboard, VisualAssertion will be able present path to failed test results in the following format

```plaintext
Screenshots are different. Details at http://maintainable-selenium.dashboard.sample.pl:8052/Home/GetTestResultPreview?testSessionId=379379&patternId=300300
```
###Setup screen resolution
TBA