# VALCO Racing

The website of **VALCO Racing**, a student engineering team from Malay College Kuala Kangsar (MCKK) competing in **STEM Racing Malaysia** (Formula 1 in Schools).

**Live site:** https://farhadmunzir.github.io/valco-racing/
**Instagram:** [@valco_racing](https://www.instagram.com/valco_racing/)

## Results

- Fastest Car Award, STEM Racing National Finals 25/26
- 2nd Place, Northern Regional Finals
- Best Portfolio Award, Northern Regional Finals

## What is on the site

- Countdown to our next event
- Results and the team's story
- Engineering section: design, build and test
- News blog with filter buttons
- Photo gallery
- Share buttons (WhatsApp, X, Telegram, Instagram, copy link)

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole website (page, styles and script in one file) |
| `img/` | All the photos used on the site |

## How to update the site

Open `index.html`, click the pencil icon, make a change and click **Commit changes**. The live site updates in about 2 minutes. Use Ctrl + F to find these parts:

- **Countdown date:** search for `var TARGET` and change the date, for example `2027-03-30T00:00:00+08:00`.
- **Instagram:** search for `IG_HANDLE`.
- **News posts:** search for `var POSTS`. Copy a whole `{ ... },` block, paste it right after `var POSTS = [` and change the text. Newest first.
- **Gallery:** search for `var GALLERY` and paste a new line such as `['img/photo.jpg', 'Caption'],` right after `var GALLERY = [`.
- **Photos:** go to the `img` folder, click **Add file**, then **Upload files**. Use lowercase file names with no spaces, and keep each photo under about 500 KB.

Keep the quote marks and commas exactly as they are. If something breaks, open the file's **History** and restore an earlier version.

## Visitor statistics

Visits are counted with [GoatCounter](https://www.goatcounter.com), a privacy-friendly counter that does not use cookies.

## Team

VALCO Racing, MCKK. Thank you to our school, teachers, sponsors and families.
