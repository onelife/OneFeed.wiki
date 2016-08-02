## Deploy ArticlePeel Web App Steps

1. Login to [Google Drive](https://drive.google.com)
2. Create a new (**New -> Google Sheets**) or open an existing Google Sheets to store project config
   1. Create the following sheets if not exist
      * Sheet named "**Peel**"
      * Sheet named "**PeelByXml**"
      * Sheet named "**Log**"
      * Sheet named "**Debug**"
      * Sheet named "**Error**"
   2. Following is an example of the content of "Peel" sheet
							
      | Name | Plan | Domain | *Code | Keys | Title | Body | *Exclude | *Exclude_Parent
      | ---|---|---|---|---|---|---|---|---
      | Example_linuxeden | a | www.linuxeden.com ||| `div.title` | `div.content` | `div[style*="FLOAT"],.dede_pages` | `.wumii-hook`
      | Example_36kr | b | 36kr.com | `<script.*?(var\s+props.*?)<\/script, props["detailArticle|post"]` | `{"title": "content.title", "content":"content.content", "author":"content.user.name", "date":"content.published_at", "picture":"content.cover", "source":"eval(content.source_urls)", "tag":"eval(content.extraction_tags).map(function(i){return i[0];})"}`

      * **Name**: Feed name
      * **Plan**: Peel plan, a = parse html, b = parse JavaScript
      * **Domain**: Feed domain
      * **\*Code**: For plan b, 2 parts are separated by ','. The former is regular expression feed into "match()" to get the JavaScript with article content. The later is JavaScript feed into "eval()" to get article content (associative array)
      * **Keys**: For plan b, some JavaScript in JSON format feed into "JSON.parse()" and "eval()" to get article content details
      * **Title**: For plan a, regular expression feed into "find()" to get article title
      * **Body**: For plan a, regular expression feed into "find()" to get article content
      * **\*Exclude**: For plan a, regular expression feed into "find()" to remove unwanted elements, multiple elements are separated by ','.
      * **\*Exclude_Parent**: For plan a, regular expression feed into "find()" to remove unwanted elements' parents, multiple elements are separated by ','.
  3. Following is an example of the content of "PeelByXml" sheet
							
      | Name | Plan | Domain | *Code | Keys | *Title | *Body | *Exclude
      | ---|---|---|---|---|---|---|---
      | Example_linuxeden | a | www.linuxeden.com ||| `<(div_\d+) class="title">([\s\S]+?)<\/\1>,2` | `<(div_\d+) class="content">([\s\S]+?)<\/\1>,2` | `<(div_\d+) style="FLOAT[\s\S]+?<\/\1>,<(div_\d+) class="dede_pages"[\s\S]+?<\/\1>,<(div_\d+) class="wumii-hook"[\s\S]+?<\/\1>,<(p_\d+) style="display: none[\s\S]+?<\/\1>`
      | Example_36kr | b | 36kr.com | `<script.*?(var\s+props.*?)<\/script, props["detailArticle|post"]` | `{"title": "content.title", "content":"content.content", "author":"content.user.name", "date":"content.published_at", "picture":"content.cover", "source":"eval(content.source_urls)", "tag":"eval(content.extraction_tags).map(function(i){return i[0];})"}`

      * **\*Title**: For plan a, 2 parts are separated by ','. The former is regular expression feed into "match()". The later is the index of the match result.
      * **\*Body**: For plan a, 2 parts are separated by ','. The former is regular expression feed into "match()". The later is the index of the match result.
3. Create a Google Apps Script project (**New -> More -> Google Apps Script**)
   * You may want to rename the default project name, "Untitled project".
4. Copy and paste the code
   1. For each js file in folders "**ArticlePeel**" and "**Common**", create a new script file (**File -> New -> Script file**) and paste the content.
   2. For each html file in folder "**ArticlePeel**", create a new html file (**File -> New -> Html file**) and paste the content.
   3. You may want to rename the default file name.
5. Modify the following settings in **Setting.gs** (or the script file corresponding to Setting.js)
   * **YOUR_SPREADSHEET_ID**: Please replace with the ID of the Google Sheets file in step 2.
6. Publish the project (**Publish -> Deploy as web app...**)
   1. **Execute the app as**: You may select "**Me**" to let the app able to access the Google Sheets in step 2.
   2. **Who has access to the app**: You may select "**Anyone, even anonymous**" to allow other apps or people to access.
   3. After deployed, copy the url under "**Current web app URL**".
7. Test
   1. Run the functions whose name start with "test" (e.g. testByXml()).
      * A dialog will pop up to let you "**review permissions**". To continue, you have to choose "**allow**".
   2. Paste the web app url into the browser's address bar, append **url** and **format** parameters (e.g. ?url=http://www.linuxeden.com/html/news/20160727/167247.html&format=json) and go.
   3. If any error occurred, please review Setting.gs or report the issue.