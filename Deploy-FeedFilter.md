## Deploy FeedFilter Web App Steps

1. Login to [Google Drive](https://drive.google.com)
2. Create a new (**New -> Google Sheets**) or open an existing Google Sheets to store project config
   1. Create the following sheets if not exist
      * Sheet named "**Feed**"
      * Sheet named "**Log**"
      * Sheet named "**Debug**"
      * Sheet named "**Error**"
   2. Following is an example of the content of "Feed" sheet

      | Name | Peel | DeliverTo | Url | *Filter | *NoList
      | ---|---|---|---|---|---
      | Example_linuxeden | 1 | me@onenote.com | http://www.linuxeden.com/rss.php | category,title | 开源美图,软件更新资讯,每日文章精选,一周文章精选,本周精彩评论
      | Example_36kr | 1 | me@onenote.com | http://36kr.com/feed

      * **Name**: Feed name
      * **Peel**: Peel flag, 1 = Peel, 0 = Not peel
      * **DeliverTo**: Email address to send
      * **Url**: Feed url
      * **Filter**: RSS element names to filter, multiple elements are separated by ','. If anyone matched, then check its value.
      * **NoList**: RSS element values to filter, multiple elements are separated by ','. If anyone matched, then remove the corresponding article.
3. Create a Google Apps Script project (**New -> More -> Google Apps Script**)
   * You may want to rename the default project name, "Untitled project".
4. Copy and paste the code
   1. For each js file in folders "**FeedFilter**" and "**Common**", create a new script file (**File -> New -> Script file**) and paste the content.
   2. For each html file in folder "**FeedFilter**", create a new html file (**File -> New -> Html file**) and paste the content.
   3. You may want to rename the default file name.
5. Modify the following settings in **Setting.gs** (or the script file corresponding to Setting.js)
   * **YOUR_SPREADSHEET_ID**: Please replace with the ID of the Google Sheets file in step 2.
   * **YOUR_PEEL_APP_ID**: Please replace with the ID of the [ArticlePeel app] if any of the Peel flags is 1 in step 2.
6. Publish the project (**Publish -> Deploy as web app...**)
   1. **Execute the app as**: You may select "**Me**" to let the app able to access the Google Sheets in step 2.
   2. **Who has access to the app**: You may select "**Anyone, even anonymous**" to allow other apps or people to access.
   3. After deployed, copy the url under "**Current web app URL**".
7. Test
   1. Run the functions whose name start with "test" (e.g. testFetchRss()).
      * A dialog will pop up to let you "**review permissions**". To continue, you have to choose "**allow**".
   2. Paste the web app url into the browser's address bar, append "**feed**" and (optional) "**peel**" (which overrides config) parameters (e.g. ?feed=Example_36kr&peel=1) and go.
   3. If any error occurred, please review Setting.gs or report the issue.

[ArticlePeel app]: Deploy-ArticlePeel