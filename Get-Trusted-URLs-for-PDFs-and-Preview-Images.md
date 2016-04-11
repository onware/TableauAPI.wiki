If your client is configured for Trusted Authentication, you can use the TrustedUrl class to retrieve one-time use URLs to access Preview Images and PDF Exports of Views. The TrustedUrl class has a helper method to add parameters to the View query.


    public class Workbooks
    {  
        public void GetPdfAndPreviewImageUrls()  
        {  
            var logs = new TaskStatusLogs();
            var url = new TableauServerUrls("http://", "tableauserver", "MyTableauSite", 1000, ServerVersion.server9);
            var signIn = new TableauServerSignIn(url, "myUser", "myPassword", logs);
            signIn.ExecuteRequest();
            
            var workbooks =
                new DownloadWorkbooksList(
                    new TableauServerUrls(ServerProtocol.Http, "10.107.0.240:8000", "ITCostSurvey", 10, ServerVersion.Server9),
                    signIn);
            workbooks.ExecuteRequest();
            var workbook = workbooks.Workbooks.First();
            var viewQuery = new DownloadViewsForWorkbookList(workbook.Id, url, signIn);
            viewQuery.ExecuteRequest();
            var view = viewQuery.Views.First();
            
            var trustedUrls = new TrustedUrls(workbook.Name.Replace(" ", string.Empty), view.Name.Replace(" ", string.Empty), url, signIn);

            // Add properties which are required for the View
            trustedUrls.AddViewParameter("ProjectId", new Guid("dbad434a-c55a-46d2-bc00-e45eec37ad1c"));
            
            var pdfUrl = trustedUrls.GetExportPdfUrl();
            var previewImageUrl = trustedUrls.GetPreviewImageUrl();            
        }  
    }