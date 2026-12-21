# Mr Yuga — Shared Phone Directory

This is the standalone Mr Yuga version of the existing Master Portal Phone Directory.
It uses the SAME Firebase project and SAME Firestore document:

- Firebase project: dr-prevents-master-portal
- Cloud Firestore document: workspaceData/phone_directory

Both websites listen to the same document in real time. Authorized contact edits
on either website update the same data. The new website never creates or seeds a
second directory and never imports older browser-local contact data. The existing
Master Portal and its four other tools do not need to be modified.

## Deploy the new website
1. Go to https://github.com/new.
2. Create a **new** repository named `mr-yuga-phone-directory`, if available.
   Do not replace the existing `dr-prevents-master-portal` repository.
3. Upload this `index.html` (and optionally this README.md) to the new repository.
   Do not upload the archive itself or the previous separate-project template.
4. Commit to `main`. Open **Settings → Pages**.
5. Source: **Deploy from a branch**. Branch: **main**. Folder: **/(root)**. Save.
6. After the GitHub Pages workflow succeeds, open its published HTTPS URL.
   If the repository owner is Yuga146 and its name is mr-yuga-phone-directory,
   the expected URL is https://yuga146.github.io/mr-yuga-phone-directory/.
   Actual availability/deployment must be checked.

## Firebase
- No new Firebase project, web app, database, document or Firebase config is needed.
- Keep the existing Master Portal Firebase rules. The already-published rule
  allowing `get, create, update` on `workspaceData/phone_directory` to staff
  listed in `authorized_staff` is compatible with this website.
- Sign in with the existing authorized Firebase staff account. If using a different
  hostname, confirm it is permitted by Authentication settings as needed.
- If the site says **Shared directory not initialized**, open and sign in to the
  original Master Portal's Phone Directory first. This new website never overwrites
  or seeds the existing document.
- If the site shows **Firebase synced**, it has received a server-confirmed Firestore
  snapshot. Add a temporary test contact on the Master Portal, confirm it appears
  on the Mr Yuga website, and then remove it. With admin editing enabled, test the
  reverse direction as well.
- The existing authorized_staff rule allows all authorized staff database-level
  contact writes. The familiar admin PIN is only a convenience UI lock, not a
  server-side permission. Use separate Firebase roles/rules if a true read-only
  staff account is needed.
- Never put real staff passwords, service-account keys or contact phone numbers in
  public GitHub source. Contact data is loaded from the authorized Firestore
  document; the source contains no seeded phone numbers or contact records.
- The website has passed simulated transaction/subscription tests. Actual Firebase
  rules, staff authentication, site deployment and synchronization remain to be
  verified live.
