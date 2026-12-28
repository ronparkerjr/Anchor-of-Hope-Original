# Anchor of Hope Original

A snapshot of the original Anchor of Hope Church website (https://anchorchurchdenver.org/), captured on December 28, 2026 as the "before" for a site redesign.

## Viewing it

Download the repository and open `index.html` in a browser. No build step or server is needed.

| Page | File |
| --- | --- |
| Home | `index.html` |
| Need Prayer? Questions? | `need-prayer-questions.html` |
| About | `about.html` |
| Page not found | `404.html` |

`screenshots-of-original/` holds full-page screenshots of the live site at desktop, tablet and phone widths (cookie notice hidden).

## Differences from the live site

The pages look the same, but a few things behind the scenes were changed on purpose:

- Images, fonts and scripts are stored here instead of loading from GoDaddy.
- The contact form does not send. It shows the site's own error message, so test messages never reach the church.
- GoDaddy visitor tracking and the offline service worker were removed.
- Pages are marked `noindex` so a hosted copy does not compete with the real site in search results.
- Page addresses end in `.html`.

The map on the contact page shows "Oops! Something went wrong." The live site had the same error on the capture date. The map is the one part that still loads from Google, so it needs an internet connection.
