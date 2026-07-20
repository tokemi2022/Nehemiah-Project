PROJECT NEHEMIAH DASHBOARD - DEPLOY GUIDE
==========================================

WHAT'S IN THIS FOLDER
- index.html  (the whole website - one file)
- logo.png    (your church logo, referenced by the page)

STEP A - PUBLISH THE TWO SAFE TABS (in Google Sheets)
1. Open your Nehemiah spreadsheet.
2. File > Share > Publish to web.
3. In the first dropdown choose ONLY "Calculations" (NOT entire document).
4. In the second dropdown choose "Comma-separated values (.csv)".
5. Click Publish, copy the link.
6. Repeat steps 2-5 choosing "Content".
   !! Never publish Form Log, Members, or "Entire document" - they contain real names.

STEP B - CONNECT THE FEEDS
1. Open index.html in any text editor (Notepad works).
2. Near the top of the <script> section find:
      const CALC_CSV_URL = "";
      const CONTENT_CSV_URL = "";
3. Paste each published link between the quotes. Save.

STEP C - HOST FREE ON GITHUB PAGES
1. Create a free account at github.com.
2. New repository > name it e.g. nehemiah-dashboard > Public > Create.
3. "Uploading an existing file" > drag index.html and logo.png > Commit.
4. Settings > Pages > Source: "Deploy from a branch" > Branch: main, / (root) > Save.
5. After ~1 minute your dashboard is live at:
      https://<your-username>.github.io/nehemiah-dashboard/
6. Share that link with members (WhatsApp group works well).

UPDATING
- New payments: financial secretary submits the Google Form. Dashboard updates
  automatically (published sheets refresh within a few minutes).
- Scripture / milestones / help items: edit the Content tab. No code changes ever.

NOTES
- Until Step B is done the page shows sample data with a yellow notice.
- Amounts are in EUR, displayed as-is (no thousands).
- The page tells search engines not to index it (noindex), so it stays
  reachable only by people who have the link.
