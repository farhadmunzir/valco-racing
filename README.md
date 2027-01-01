# VALCO Racing

The website of **VALCO Racing**, a student engineering team from Malay College Kuala Kangsar (MCKK) competing in **STEM Racing Malaysia** (Formula 1 in Schools).

**Live site:** https://farhadmunzir.github.io/valco-racing/
**Instagram:** [@valco_racing](https://www.instagram.com/valco_racing/)
**Telegram:** [t.me/valcoracing](https://t.me/valcoracing)

## Results

- Fastest Car Award, STEM Racing National Finals 25/26
- 2nd Place, Northern Regional Finals
- Best Portfolio Award, Northern Regional Finals

## Sponsors

Universiti Teknologi MARA, Jabatan Perdana Menteri, MZR, Class of '87 and Xperts.my. Thank you for supporting the team.

## What is on the site

- Countdown to our next event
- Results and the team's story
- Engineering section: design, build and test
- News blog with filter buttons
- Photo gallery with a full-screen viewer
- Sponsors with their logos, and a "Sponsor us" card that opens our Instagram
- Share buttons (WhatsApp, X, Instagram, Telegram, copy link)

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole website (page, styles and script in one file) |
| `img/` | All the photos and sponsor logos used on the site (logos are named `logo-name.png`) |
| `README.md` | This page |

## How to update the site

Open `index.html`, click the pencil icon, make a change and click **Commit changes**. The live site updates in about 2 minutes (do a hard refresh with Ctrl + Shift + R to see it). Use Ctrl + F to find these parts:

- **Countdown date:** search for `var TARGET` and change the date, for example `2027-03-30T00:00:00+08:00`. The label under "Next lights out" is the line with `id="cdLabel"`.
- **Instagram:** search for `IG_HANDLE`.
- **Telegram link:** search for `t.me/valcoracing`. It appears in the Telegram share button and in the footer.
- **News posts:** search for `var POSTS`. Copy a whole `{ ... },` block, paste it right after `var POSTS = [` and change the text. Newest first.
- **Sponsors:** search for `var SPONSORS`. Copy a whole `{ ... },` block, paste it right after `var SPONSORS = [` and change the `name`, `note`, `logo` and optional `url`. For the logo, upload the image to the `img` folder and write its path, for example `'img/logo-newsponsor.png'`. Use `''` if there is no logo.
- **Gallery:** search for `var GALLERY` and paste a new line such as `['img/photo.jpg', 'Caption'],` right after `var GALLERY = [`.
- **Photos:** go to the `img` folder, click **Add file**, then **Upload files**. Use lowercase file names with no spaces, and keep each photo under about 500 KB.

Keep the quote marks and commas exactly as they are. If something breaks, open the file's **History** and restore an earlier version.

## Visitor statistics

Visits are counted with [GoatCounter](https://www.goatcounter.com), a privacy-friendly counter that does not use cookies.

## Team

VALCO Racing, MCKK. Thank you to our school, teachers, sponsors and families.
