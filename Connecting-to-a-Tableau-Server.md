You will need two classes in order to be able to connect to Tableau using this API wrapper.

The **TableauServerUrls** class is used to define a the Tableau server you want to connect to. It takes the following parameters in its constructor.  
_protocol_: "http://" or "https://" as a string  
_serverName_: hostname, IP address or FQDN of the Tableau server  
_siteName_: The name of your tableau site (i.e.: http:// tableauserver.local/#/sites/**MySiteName**/ )  
_pageSize_: Size of pages returned from the API  
_serverVersion_: member of the ServerVersion enum. Currently only **server9** is supported.  

    var url = new TableauServerUrls("http://", "tableauserver", "MyTableauSite", 1000, ServerVersion.server9);

You will also need the **TableauServerSignIn** class in order to authenticate. It takes the following parameters in its constructor.  
_onlineUrls_: an instance of a TableauServerUrls  
_userName_: the username you are using to connect to Tableau. If AD integration is enabled, this would include your domain name  
_password_: the password for the username provided  
_statusLog_: an instance of **TaskStatusLog** which is used for logging any errors provided by the API.  

After instantiating the object, you will need to call the ExecuteRequest() method, which ensures the UserID property is set through a request to the Tableau server. This UserID is required for all other REST API calls.

    var logs = new TaskStatusLogs();
    var signIn = new TableauServerSignIn(url, "myUser", "myPassword", logs);
    signIn.ExecuteRequest();

    public class Workbooks
    {  
        public ICollection<ServerData.SiteWorkbook> GetWorkbooks()  
        {  
            var logs = new TaskStatusLogs();
            var url = new TableauServerUrls("http://", "tableauserver", "MyTableauSite", 1000, ServerVersion.server9);
            var signIn = new TableauServerSignIn(url, "myUser", "myPassword", logs);
            signIn.ExecuteRequest();

            var workbooksRequest = new DownloadWorkbooksList(url, signIn);
            workbooksRequest.ExecuteRequest();
            foreach (var workbook in workbooksRequest.Workbooks) {
                //TODO: Do something with the workbook.
            }
        }  
    }