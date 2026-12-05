# CBS Claim Form App

Telegram Mini App for CBS expense claim forms. Hosted on GitHub Pages from the `gh-pages` branch. To publish: push to `main`, then `git push origin main:gh-pages`.

The server part (`Code.gs`) lives in Google Apps Script.

## Web version

The same page opened in a normal browser (outside Telegram) is the web version: https://ernoxq.github.io/claimformapp/
- Sign-in: email + password (code by email for sign-up and new password). The password never leaves the browser: PBKDF2 turns it into a login proof and a key that unlocks the person's own encryption key; the server keeps only the locked copy.
- Telegram users can add email + password in the Mini App (Profile → Web version) and see the same forms on the web.
- Sent forms are downloaded (ZIP / Excel / receipts) or handed to the mail app via the share sheet — nothing is emailed by the server.
- Server side: section 14 of `Code.gs` (accounts, sessions, `download`).
