## Deploy FeedDeliver Web App Steps

1. Login to [Google Drive](https://drive.google.com)
2. Create a new (**New -> Google Sheets**) or open an existing Google Sheets to store project config
   1. Create the following sheets if not exist
      * Sheet named "**Feed**"
      * Sheet named "**Record**"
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
   1. For each js file in folders "**FeedDeliver**" and "**Common**", create a new script file (**File -> New -> Script file**) and paste the content.
   2. You may want to rename the default file name.
5. Modify the following settings in **Setting.gs** (or the script file corresponding to Setting.js)
   * **YOUR_SPREADSHEET_ID**: Please replace with the ID of the Google Sheets file in step 2.
   * **YOUR_FEED_APP_ID**: Please replace with the ID of the [FeedFilter app].
   * **YOUR_PEEL_APP_ID**: Please replace with the ID of the [ArticlePeel app].
6. Test
   1. Run the functions whose name start with "test" (e.g. testSaveToDrive()).
      * A dialog will pop up to let you "**review permissions**". To continue, you have to choose "**allow**".
   2. If any error occurred, please review Setting.gs or report the issue.
7. (Optional) Set trigger to run the script automatically (**Resources -> Current project's triggers -> Click here to add one now.**)
   1. **Run**: Select "**testSaveToDrive**" or "**testSendToEmail**".
   2. **Events**: E.g. "**Every 2 hours**".
   3. Click "**Save**".

[FeedFilter app]: Deploy-FeedFilter
[ArticlePeel app]: Deploy-ArticlePeel