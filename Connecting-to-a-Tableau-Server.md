You will need two classes in order to be able to connect to Tableau using this API wrapper.

The **TableauServerUrls** class is used to define a the Tableau server you want to connect to. It takes the following parameters in its constructor.  
_protocol_: "http://" or "https://" as a string  
_serverName_: hostname, IP address or FQDN of the Tableau server  
_siteName_: The name of your tableau site (i.e.: \http://tableauserver.local/#/sites/**MySiteName**/ )
_pageSize_: Size of pages returned from the API  
_serverVersion_: member of the ServerVersion enum. Currently only **server9** is supported.  

    var url = new TableauServerUrls("http://", "tableauserver", "MyTableauSite", 1000, ServerVersion.server9);

You will also need the **TableauServerSignIn** class in order to authenticate.

    public class CodeTest  
    {  
        public void Connect()  
        {  
            //TODO: Put in a connection here.  
        }  
    }