# Seasia email signature for Outlook

Built from the email signature design in the *Seasia-Printing-Assets* Figma file.

## What's in this folder

| File | Who it's for |
|---|---|
| `index.html` | **The signature generator, for employees.** It's the default page, so it opens first when the folder is hosted on a website. Employees type their name, position and email, click **Copy signature**, and paste it into Outlook. It's a single file that works offline, with the images built in. |
| `Seasia-Signature-Template.htm` | The same signature with the placeholders `[name]`, `[Position]`, `[email-id]`, for filling in by hand or for IT tools. |
| `images/` | The signature graphics as high-resolution PNGs. You only need these if you decide to host the images online (see below). |

## Rolling it out

1. Share `index.html` with employees (Teams, SharePoint, email or the intranet), or host this folder on a website and share the link.
2. Each employee opens it in Chrome or Edge, fills in the 3 fields and clicks **Copy signature**.
3. They paste it into Outlook. The page lists the exact steps for new Outlook / Outlook on the web, classic Outlook for Windows, and Outlook for Mac.

## Filling in the template by hand

1. Open `Seasia-Signature-Template.htm` in Notepad.
2. Use **Edit → Replace → Replace All** for `[name]`, `[Position]` and `[email-id]`. The email appears twice, once in the visible text and once in the mailto link, and Replace All updates both.
3. Save the file and open it in Chrome or Edge. Press **Ctrl+A**, then **Ctrl+C**, and paste into Outlook's signature editor.

## Optional: host the images

By default, the images travel inside each email, so there is nothing to set up. If you'd rather keep emails lighter, upload the four files in `images/` to a public web address (for example, a folder on the company website). Then set that address near the bottom of `index.html`:

```js
var IMAGE_BASE_URL = "https://www.seasiainfotech.com/email-signature/";
```

Signatures generated after that change link to the hosted files. Some mail apps ask recipients to "download pictures" before showing hosted images.

## Design notes

- **Font:** the text uses Arial. Email apps can't load Urbanist, so without this, recipients would see whatever fallback font their app picks. The logo panel, icons and arcs are images, so the brand look stays the same.
- **Phone number:** the phone row is hidden in the Figma frame, so it isn't included.
- **Size:** the signature is 654 × 180 px, the same as the Figma frame. Images are exported at 2× (icons at 3×) so they stay sharp on high-resolution screens.
