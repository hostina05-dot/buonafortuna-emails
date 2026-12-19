# BVONA FORTVNA Holiday Offer, import into Shopify

The email is already coded. Nothing needs to be rebuilt block by block.

## What is in this folder
- `bvona-fortvna-holiday-v3-shopify.html` — the email, ready to paste
- `images/` — 11 files the email uses

## 1. Upload the images
Shopify admin, Content, Files, Upload files.

Upload all 11 files from `images/`. Do not rename them. The HTML already points
at the store CDN path `cdn.shopify.com/s/files/1/0590/4777/2325/files/`, so the
filenames have to stay exactly as they are.

## 2. Check one address
Open this in a browser after the upload:

https://cdn.shopify.com/s/files/1/0590/4777/2325/files/bf-holiday-logo.png

If the logo loads, every other image will load too.

If it does not, open Files, copy the real URL of any uploaded image, and replace
the part before the filename everywhere in the HTML. It is one find and replace.

## 3. Add the postal address
In the footer of the HTML there is a placeholder: `[POSTAL ADDRESS]`.

Search the file for that text and replace it with the real company postal
address, keeping the rest of the line. The finished line should read like
`BVONA FORTVNA, 123 Example Street, Toronto ON M5V 1A1, Canada`.

Delete the square brackets as well. Canadian anti-spam law requires a physical
address in every marketing email, so the campaign should not go out while the
placeholder is still there.

## 4. Confirm the end date
The email says **Offer ends December 31**. Change the date in the HTML if the
campaign runs to a different day.

## 5. Create the campaign
Shopify admin, Apps, Messaging (formerly Shopify Email), Create campaign,
**Code your own**.

Either paste the contents of the HTML file, or click Import and select the file.

## 6. Send a test
Send a test to any of your own email addresses before the campaign goes out to the list.
Open it on a phone and on a laptop.

Check: the bar at the top, the logo, the main photo, both editorial blocks,
the three product tiles with the animated charm, and the footer.

## Notes
- Shopify checks for `{{ unsubscribe_url }}` and `{{ open_tracking_block }}`.
  Both are already in the file. Do not delete them.
- The code limit is 500 KB per email. This email is 15 KB.
- Custom code can only be edited from a desktop, not from the Shopify mobile app.
- Every bag in every photo links to that exact bag with that exact charm.
  If a product URL changes on the site, the link in the email has to change too.
- The animated charm tile is a GIF, so it carries one link for all frames.
  It opens the Symbols page. Outlook on Windows shows the first frame only,
  which is the Serpente, and that is expected.
