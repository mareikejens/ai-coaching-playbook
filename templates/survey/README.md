# Pre-session survey (self-hosted)

A branded web survey to send clients before session 1. One static HTML page
posts the answers to a Google Apps Script web app, which stores each
submission as a response in a private Google Form that it creates for you.

```
client's browser ──POST (JSON)──▶ Apps Script doPost ──▶ Google Form responses
        ▲                                                        │
  GitHub Pages (index.html)                              responses Sheet     
```

No answers are ever stored in the page or the repo that hosts it.

## Files

| File | What it is |
|---|---|
| `index.html` | The survey. Self-contained, vanilla JS, no build step. |
| `apps-script/Code.gs` | Creates the Google Form and its responses Sheet (`setupForm`) and serves the webhook (`doPost`). Runs in your Google account. |
| `questions.csv` | The same questions as a spreadsheet. Import into Google Sheets (File > Import) to keep a question bank or build your own form. |

## Setup (one time, about 10 minutes)

1. **Create the Apps Script project.** Go to script.google.com, click
   **New project**, delete the stub code, paste in all of
   `apps-script/Code.gs`. At the top, replace `[YOUR EMAIL]` in
   `NOTIFY_EMAIL` with the address that should get a copy of every
   submission (or leave it to use your Google account's address). Save.
2. **Create the Form.** In the function dropdown pick `setupForm`, click
   **Run**, approve the permission prompt. It creates the Form and a
   Google Sheet that collects every response; the log shows both links.
   You do not need to create either by hand.
3. **Deploy the webhook.** **Deploy > New deployment > Web app.**
   - Execute as: **Me**
   - Who has access: **Anyone** (anything stricter puts your clients behind a
     Google login and their answers are lost)
   - Click **Deploy** and copy the **Web app URL** (it ends in `/exec`).
4. **Configure the page.** In `index.html`, near the top of the `<script>`
   block, set the three constants:
   ```js
   const COACH_NAME  = "[COACH NAME]";
   const COACH_EMAIL = "[YOUR EMAIL]";
   const WEBHOOK_URL = "PASTE_YOUR_WEB_APP_URL_HERE";
   ```
   The name and email fill every placeholder on the page. Optionally add
   your logo where the HTML comments say so, and change the colours in the
   `:root` block.
5. **Host the page.** Any static host works. With GitHub Pages: put
   `index.html` in a repo, then **Settings > Pages > Deploy from a branch**,
   pick your branch and folder. The page carries a `noindex` tag, so search
   engines skip it.
6. **Test one submission, twice.** Open the live URL, submit a run named
   "Test", check it shows up in the Form's **Responses** tab and in your
   inbox. Then repeat in a private window where you are **not** signed in to
   Google. If access is set wrong, your own test works and everyone else's
   fails silently. Delete the test responses afterwards.

## Changing the code or questions later

- Pasting new code is not enough. Use **Deploy > Manage deployments > Edit >
  Version: New version > Deploy**. The `/exec` URL stays the same. Check that
  access is still **Anyone**, re-authorise if asked, and re-run both tests.
- Questions live in two places: the HTML (`data-key` on each `.q` block) and
  `QUESTIONS` in `Code.gs`. Keys must match. After changing them, run
  `setupForm()` again (it creates a fresh Form) and deploy a new version.
- Conditional follow-ups take the parent's number plus a letter (02a, 08a),
  so the visible numbering never skips when they stay hidden.

## How it avoids losing answers

- The POST is sent as `text/plain` so the browser skips the CORS preflight,
  which Apps Script cannot answer.
- Success only counts when the webhook replies `{ok:true}`. A plain HTTP 200
  proves nothing: Apps Script returns 200 even when `doPost` fails.
- If an ad blocker kills the request, the page falls back to a hidden form
  post. It cannot confirm delivery, so the thank-you screen also shows the
  answers and asks the client to email you a copy.
- If both routes fail, the page shows the answers to copy and email to you.
- Every attempt is saved in the client's browser (`localStorage`, keys
  starting `survey-backup-`).
- Server side, each submission is emailed to you, and the Form keeps a raw
  JSON copy. If the Form write fails, the raw answers go to your email and to
  a `survey-failed-submission-*.json` file in your Google Drive.
