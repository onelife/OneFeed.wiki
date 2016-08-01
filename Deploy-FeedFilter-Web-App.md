## Deploy FeedFilter Web App Steps

1. Login to your [Google Drive](https://drive.google.com)
2. Create a Google Sheets by **New -> More -> Google Sheets** (to store project config)
   1. 
3. Create a Google Apps Script project by **New -> More -> Google Apps Script**
   1. You may want to rename the project by click the default name, "Untitled project".
4. Copy an paste the code into the newly created project
   1. For each js file, create a new script file by **File -> New -> Script file**.
   2. For each html file (if any), create a new script file by **File -> New -> Html file**.
   3. Copy and paste the code into the newly created file
   4. You may want to rename the file by **Click :arrow_down_small: (_small downwards arrow beside the file name_) -> Rename**
5. Modify the app setting in the **Setting.gs**
   1. 
6. Publish the project by **Publish -> Deploy as web app...**
   1. **Execute the app as**: You may select **Me** to access the Google Sheets created in step 2.
   2. **Who has access to the app**: You may select **Anyone, even anonymous** to allow other scripts or people to access.
   3. After deploy, copy the url indicated by **Current web app URL**.
7. Test
   1. Run the functions whose name start with "test" (e.g. testFetchRss()).
      1. A dialog will pop up to let you **review permissions**. To continue, you have to click **allow**.
      2. If any error occurred, please review Setting.gs or report the issue.
   2. Paste the web app url into the address bar and go.
   3. 
