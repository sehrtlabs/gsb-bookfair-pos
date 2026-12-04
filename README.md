# GSB Book Fair — volunteer checkout page

This repository holds only the checkout page that volunteers open on the school iPads.
It contains **no student data**. The page shows a PIN screen; after the 6-digit volunteer PIN
is entered it talks to the Book Fair Google Sheet (via its Apps Script web app) to load
students and record sales.

- Change the PIN or sign out all iPads: in the Google Sheet, **Book Fair → Set volunteer PIN** / **Sign out all POS devices**.
- The page itself is `index.html`, published with GitHub Pages.
