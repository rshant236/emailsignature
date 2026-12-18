# Seasia email signature for Outlook

Built from the email signature design in the *Seasia-Printing-Assets* Figma file.

## What's in this folder

| File | Who it's for |
|---|---|
| `index.html` | **The signature generator, for employees.** It's the default page, so it opens first when the folder is hosted on a website. Employees type their name, position and email, pick a size, click **Copy signature**, and paste it into Outlook. It's a single file that works offline, with the images and font built in. |
| `Seasia-Signature-Template.htm` | The signature with the placeholders `[name]`, `[Position]`, `[email-id]`, for filling in by hand or for IT tools. It uses the Text style at the default 65% size. |
| `images/` | The signature graphics as high-resolution PNGs. You only need these if you decide to host the Text-style images online (see below). |
| `fonts/OFL.txt` | The licence for the Urbanist font, which the generator uses to draw the Image style. |

## Rolling it out

1. Share `index.html` with employees (Teams, SharePoint, email or the intranet), or host this folder on a website and share the link.
2. Each employee opens it in Chrome or Edge, fills in the 3 fields, adjusts the size if they like, and clicks **Copy signature**.
3. They paste it into Outlook. The page's guidelines, under the preview, have the exact steps for new Outlook / Outlook on the web, classic Outlook for Windows, and Outlook for Mac, one tab each. Mac users see the Mac steps first.

## Styles, dark mode and size

The signature always sits on a white card with a light border. The generator offers two styles:

| Style | What you get | Best for |
|---|---|---|
| **Image** (default) | The whole card becomes one picture. Outlook's dark mode recolors text and backgrounds, but it never changes pictures, so the signature looks the same in light and dark mode. Clicking it opens seasiainfotech.com. | Everyone, especially people who use dark mode. |
| **Text** | Live text on a white card, with a clickable email address. In dark mode, Outlook may turn the text light and the card dark. | People who want selectable text and a clickable email link. |

In the Image style, the email address isn't a separate link, but the picture's alt text includes the name, position, email and website. Mail apps that block pictures show that text, and screen readers read it.

The **Size** slider goes from 60% to 100% in 5% steps. Everything stays readable at every size, including the logo's tagline. The default is 65%, which fits a typical Outlook signature box:

| Size | Signature (including the white card) |
|---|---|
| 60% | 471 × 132 px |
| 65% (default) | 510 × 143 px |
| 80% | 628 × 176 px |
| 100% | 785 × 220 px |

## Filling in the template by hand

1. Open `Seasia-Signature-Template.htm` in Notepad.
2. Use **Edit → Replace → Replace All** for `[name]`, `[Position]` and `[email-id]`. The email appears twice, once in the visible text and once in the mailto link, and Replace All updates both.
3. Save the file and open it in Chrome or Edge. Press **Ctrl+A**, then **Ctrl+C**, and paste into Outlook's signature editor.

For the Image style or a different size, use `index.html` instead.

## Optional: host the images

By default, the images travel inside each email, so there is nothing to set up. If you'd rather keep Text-style emails lighter, upload the four files in `images/` to a public web address (for example, a folder on the company website). Then set that address near the bottom of `index.html`:

```js
var IMAGE_BASE_URL = "https://www.seasiainfotech.com/email-signature/";
```

Text-style signatures generated after that change link to the hosted files. Some mail apps ask recipients to "download pictures" before showing hosted images. The Image style always keeps its picture inside the email.

## Design notes

- **Text size:** the text is larger than in the Figma file (at 100%, the name is 30px instead of 20px and the details are 21px instead of 14px), so it stays easy to read at the smaller default size. At the default 65%, that's a 19.5px name and 13.65px details. A long title or email shrinks the three detail lines together so they stay the same size.
- **Logo:** the logo is 1.6× its size in the Figma file (271px wide instead of 169px at 100%; 176px at the default 65%, 163px at 60%), so its tagline "Engineer. Accelerate. Assure" stays readable at every size. The logo panel is 303px wide instead of 210px to fit it, and the card is wider to match, so the text doesn't have to shrink.
- **Arcs:** the two decorative arcs on the right are 65% of their Figma size, centred vertically and set close to the card's right edge, which leaves more room for long titles and emails.
- **Font:** the Image style is drawn with Urbanist, the font in the Figma design. The Text style uses Arial, because email apps can't load Urbanist and recipients would otherwise see whatever fallback font their app picks. Urbanist is used under the SIL Open Font License (`fonts/OFL.txt`).
- **Phone number:** the phone row is hidden in the Figma frame, so it isn't included.
- **Sharpness:** pictures are drawn at 2× (icons at 3×) so they stay sharp on high-resolution screens.
