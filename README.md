# R.o.M.E. site (application, test, leaders' portal)

One small Node.js server (Node 18+, no packages to install) that serves the ROME page, the admissions test, and a password-protected portal.

## Run it
    ADMIN_PASSWORD="a long password" SECRET="random text, 16+ characters" node server.js
Then open http://localhost:3000. Click "Portal" in the menu, log in, choose your AI provider, enter the model name and your API key, and press Test Connection.

## Put it online
Use any host that runs Node and offers a persistent disk (for example Render, Railway or Fly.io). Set ADMIN_PASSWORD and SECRET as environment variables there, set DATA_DIR to the persistent disk path, and make sure the site is served over HTTPS. Never put the password, secret or API key in a file you share.
If the host sleeps when idle (many free tiers do), the background AI review only runs while the server is awake.

## How it works
- The test's answer key lives only on the server (data/db.json). Visitors get questions with random option ids, shuffled per visitor.
- Applicants get a code to check their status. Their guild appears only after approval.
- Your API key is stored encrypted with SECRET and is never sent back to the browser. Changing SECRET makes the saved key unreadable; enter it again.
- A background worker reviews new applications with your AI and retries failures every minute (up to 5 tries each).
- Optional auto-approve only acts when confidence is above your threshold, there are no flags, and the AI agrees with the test result.

## Chromebook without Linux (browser only, using Replit)
1. In the Files app, double-click rome-site.zip and extract it.
2. Make a free account at replit.com and start a blank Node.js project.
3. Delete the starter files, then upload server.js, package.json and index.html.
4. Open Secrets and add ADMIN_PASSWORD (a long password) and SECRET (random text, 20+ characters).
5. Add Replit's built-in PostgreSQL database. It creates a DATABASE_URL secret, and the server then stores everything there. Published Replit apps lose files saved on disk every time you publish, so without the database your applications and saved API key would be wiped.
6. Press Run and test the site in the preview.
7. To keep it running all the time, use Publishing, choose Reserved VM and Web server, set the run command to `npm start`, and make sure the three secrets are in the published app's secrets. Check Replit's pricing page for the cost.
8. Open your replit.app address, click Portal, log in, then enter your AI provider, model and API key.
