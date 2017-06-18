In order to upload file using Tellurium follow these steps:
1) Add your file to the test project and set "Copy to Output Directory" to "Copy if newer". (This step is not required. You can put your file on the server and provide absolute path to the file which will be uploaded.)
2) Use WebForm wrapper and SetFieldValue to provide path to the uploaded file

```csharp
private static void TestFileUploading(IBrowserAdapter browser)
{    
    //Get form wrapper
    var form = browser.GetForm("FileUploadForm");
    
    //Upload file setting File field value
    listFilterForm.SetFieldValue("FileFieldName", "FileToUpload.docx");
}
```

**FileFormInputAdapter** is able to automate "File open dialog". It works also in Session 0. (Remote drivers are not currently supported). 

This adapter does two things:
1) Open "File open dialog"  by clicking into file input
2) Type file path into "File open dialog" and confirm selection.

If you have customized file input and **FileFormInputAdapter** is unable to open "File open dialog" you can inherit from  **FileFormInputAdapter** and override *OpenFileSelectDialog* method which is responsible for opening window for selecting files.

### Caution: File upload could not work on Windows 10 and Windows 2016 because of bug that prevents access to keyboard in session 0. 
More details could be found here https://social.technet.microsoft.com/Forums/en-US/b4e29d63-3b66-4d63-be50-207aff7d6001/no-mouse-or-keyboard-access-in-session-0?forum=win10itprogeneral
