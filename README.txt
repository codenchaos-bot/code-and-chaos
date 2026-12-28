SETUP (all free)
A. Database
1. Open sheets.new and name the sheet "Code and Chaos".
2. Extensions > Apps Script. Delete everything, paste backend/Code.gs.
3. Put your Gmail in ADMIN_EMAIL, then Save.
4. Deploy > New deployment > Web app. Execute as: Me. Who has access: Anyone.
5. Allow the permissions. Copy the URL ending in /exec.
B. Website
6. In js/config.js paste the URL: const API = "https://script.google.com/.../exec";
7. Paste YouTube links in VIDEOS. Example: 1: ["https://youtu.be/LESSON", "https://youtu.be/SOLUTION"]
C. Publish
8. Move the backend folder out first (it has your email), then drag the site folder to app.netlify.com/drop
9. Test: register, solve one problem, check that a row appears in the sheet.
LATER
- Changed Code.gs? Deploy > Manage deployments > Edit > New version.
- Release a solution: copy its PDF into pdf/ and raise SOLUTIONS_UPTO.
- Blog and QnA text: edit js/content.js.
