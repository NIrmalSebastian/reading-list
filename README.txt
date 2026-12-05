MY READING LIST  -  free, static, nothing to maintain
====================================================

Files in this folder:
  index.html              the whole app (all code and styling inside)
  manifest.webmanifest    makes it installable like an app
  sw.js                   caches the page so it opens offline
  icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon-180.png

There is no server code, no database and no build step.
Nothing here expires, runs out or needs updating.


HOW TO PUT IT ONLINE (choose one, both are free forever)
--------------------------------------------------------

A) GitHub Pages  -  recommended
   1. Create a free account at github.com (skip if you have one).
   2. Click "+" > New repository. Name it reading-list. Choose Public. Create.
   3. On the repository page click "uploading an existing file".
   4. Drag every file in this folder (not the folder itself) into the page. Commit.
   5. Go to Settings > Pages. Under "Build and deployment" set
      Source = "Deploy from a branch", Branch = "main", Folder = "/ (root)". Save.
   6. Wait about a minute. Your app is at:
      https://YOUR-USERNAME.github.io/reading-list/
   That address stays live for as long as the account exists. Free, no card.

B) Netlify Drop  -  no command line
   1. Go to app.netlify.com/drop and sign in with GitHub, Google or email.
   2. Drag this whole folder onto the page.
   3. You get a permanent address like https://something-random.netlify.app
      (you can rename it under Site settings > Change site name).

Cloudflare Pages (pages.cloudflare.com) works the same way if you prefer it.


PUT IT ON YOUR PHONE HOME SCREEN
--------------------------------
Android (Chrome): open your address, tap the three-dot menu, "Add to Home screen"
                  or "Install app".
iPhone (Safari):  open your address, tap Share, "Add to Home Screen".
It then opens full screen like a normal app and works with no internet.


WHERE YOUR BOOKS ARE STORED  -  read this once
----------------------------------------------
Your list is saved inside the browser on each device (local storage).
It is not uploaded anywhere, so it costs nothing and nobody can read it.

Consequences:
  - The list survives closing the browser, restarting the phone, and being offline.
  - A different device or a different browser starts empty.
  - Clearing the browser's site data, or "Clear all data" on the phone, deletes it.

So tap "Export backup" now and then. It downloads reading-list-backup.json.
"Import backup" on another device loads that file in, and merges without duplicates.

If you ever want the same list on every device automatically, that needs a
small online database behind the app. Free tiers for that exist but they can
pause inactive projects, which is exactly the upkeep you said you don't want.
Export/import is the zero-maintenance way to move the list around.
