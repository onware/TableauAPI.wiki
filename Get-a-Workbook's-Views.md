
    public class Workbooks
    {  
        public ICollection<ServerData.SiteView> GetViews()  
        {  
            var logs = new TaskStatusLogs();
            var url = new TableauServerUrls("http://", "tableauserver", "MyTableauSite", 1000, ServerVersion.server9);
            var signIn = new TableauServerSignIn(url, "myUser", "myPassword", logs);
            signIn.ExecuteRequest();

            var workbooksRequest = new DownloadWorkbooksList(url, signIn);
            workbooksRequest.ExecuteRequest();
            foreach (var workbook in workbooksRequest.Workbooks) {
                var workbookViewsRequest = new DownloadViewsList(workbook.Id, url, signin);
                workbookViewsRequest.ExecuteRequest();
                return workbookViewsRequest.Views;
            }
        }  
    }