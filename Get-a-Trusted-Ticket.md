The following is an example of how to get a Ticket from the Tableau server for a trusted url (e.g.: PDF export or Preview Image of a View https://onlinehelp.tableau.com/current/server/en-us/trusted_auth.htm).  

If it returns -1, then you should refer to https://onlinehelp.tableau.com/current/server/en-us/trusted_auth_trouble_1return.htm for troubleshooting information.

    public class Workbooks
    {  
        public ICollection<ServerData.SiteView> GetTicket)  
        {  
            var logs = new TaskStatusLogs();
            var url = new TableauServerUrls("http://", "tableauserver", "MyTableauSite", 1000, ServerVersion.server9);
            var signIn = new TableauServerSignIn(url, "myUser", "myPassword", logs);
            signIn.ExecuteRequest();

            var ticketRequest = new TableauServerTicket(url, signIn);
            var ticket = ticketRequest.ExecuteRequest();            
            Assert.AreNotEqual(-1, ticket); // if  we receive -1, then the call was unsuccessful    
        }  
    }