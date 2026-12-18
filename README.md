# ICNAEE’27 website

This is the website of the International Congress on the Nexus among AgroBiosciences - Energy and Environment (ICNAEE’27), held on April 7–8, 2027 at Université Ibn Tofail, Kénitra.

It is a static site, made only of HTML files, two text configuration files and images. It needs no database, no build step and no installation. You can host it anywhere that serves plain files.

This guide explains how to keep the site up to date after you receive the code.

---

## 1. Before the congress: publish the programme

On the site, the **Download the programme** button shows "Coming soon" until you switch it on. When the final programme is ready:

1. **Replace the PDF.** Put the new programme in `assets/Downloadables/`, named exactly:

   ```
   ICNAEE_2027_Programme.pdf
   ```

   It must replace the existing file, with the same name and the same capitals.

2. **Switch the button on in both configuration files.** Open `site.config.fr.json`, find the `"programme"` block, and change `"visible": false` to `"visible": true`:

   ```json
   "programme": {
     "visible": true,
     "pdfUrl": "assets/Downloadables/ICNAEE_2027_Programme.pdf",
     ...
   }
   ```

   Then make the same change in `site.config.en.json`. If you change only one file, the button works in one language only.

   Search for `"programme"`, not for `"visible"`. The announcement `"banner"` block also has a `"visible"` entry, and that one is a different switch.

3. **Upload the changed files** to the server: the new PDF and both configuration files.

4. **Check the site.** Open it, reload with Ctrl+F5, and click **Download the programme** in both French and English.

---

## 2. Files you will work with

| File / folder | What it holds |
|---|---|
| `site.config.fr.json` | All the French text and settings: dates, committees, speakers, programme, page labels |
| `site.config.en.json` | The same in English, with exactly the same structure |
| `index.html` | The main page: layout and styles. Rarely needs changes |
| `inscription.html` | The registration page: prices and bank details |
| `assets/Downloadables/` | Files visitors download: programme, flyers, abstract template |
| `assets/Photos/web/` | Speaker and chair photos the site shows (small square `.webp` files) |
| `assets/Logos/` | Logos: banner, partners |

**Rule of thumb: every text change is made twice**, once in `site.config.fr.json` and once in `site.config.en.json`.

Entries whose name starts with `_` (such as `_programmeHelp`) are notes that explain the setting below them. The site ignores them.

---

## 3. Common updates

### Change a date
Edit the `"dates"` block in both configuration files. Each date has a `date` field, the text shown on the site, and an `isoDate` field in the form `YYYY-MM-DD`, which the countdown uses. Change both.

The congress dates shown in the banner are in the `"event"` block, under `displayDates` and `startDate`.

### Show an announcement at the top of the page
In the `"banner"` block, set `"visible": true` and write the `message`. Set it back to `false` to hide it.

### Change what the countdown shows
Set `"phase"` to one of the following values:

| Phase | When to use it |
|---|---|
| `pre-submission` | Before abstract submission opens |
| `submission-open` | While abstracts can be submitted |
| `under-review` | After the submission deadline, while abstracts are reviewed |
| `registration` | While participants register |
| `live` | During the congress |
| `concluded` | After the congress |

The texts for each phase are in the `"phases"` block.

### Committees
Committee members are listed in the `"committee"` block, in display order:

- `honor`: the honorary committee
- `chairs`: the congress chairs. `tag` is the label on the card, for example "Co-Chair"
- `scientific`: the scientific committee, in groups, each with a `label` and a list of `members`
- `organizing`: the organizing committee

A member looks like this:

```json
{ "name": "Pr. First Last", "affil": "FS Kénitra" }
```

- `affil` is optional. When the abbreviation is in the `"affiliations"` list, visitors see the full name when they hover over it.
- `photo` is optional too. Use it to show a picture, as for the chairs.
- The member counts under the banner are calculated automatically.

### Speakers and photos
Speakers are in the `"speakers"` block. To add a photo:

1. Put a small, square image (about 320×320 px) in `assets/Photos/web/`.
2. Set `"photo": "assets/Photos/web/file-name.webp"` for that speaker.

Until the photo arrives, set `"avatar": "grey"` (and no `photo`) to show a plain grey circle instead of initials. Once the photo is in, remove `"avatar": "grey"`.

### Replace a flyer or the abstract template
Put the new file in `assets/Downloadables/` with exactly the same name as the old one:

- `ICNAEE_2027_flyer(fr).pdf`
- `ICNAEE_2027_flyer(en).pdf`
- `ICNAEE27 Abstract template.docx`

If you must use a different name, update the paths in both configuration files: `flyerUrl` in the `"programme"` block and `templateUrl` in the `"submission"` block.

### Registration fees and bank details
These are written directly in `inscription.html`:

- **Prices:** search for `price-amount`.
- **Account number:** search for `account-no`.

The beneficiary and bank name are page labels. They are under `reg.beneficiaryVal` and `reg.bankVal` in the `"ui"` block of both configuration files.

### Social media links
The footer of the main page shows three icons: X (Twitter), ResearchGate and LinkedIn. **They currently point nowhere** (`href="#"`). Fill them in once the congress accounts exist.

The links are written directly in `index.html`, not in the configuration files, so you change them only once for both languages. Search for `footer-social`. Each icon is one line:

```html
<a href="#" class="social-link" aria-label="LinkedIn"><svg ...>...</svg></a>
```

**To set a link:** replace `#` with the full address of the page, starting with `https://`. Add `target="_blank" rel="noopener"` so the page opens in a new tab:

```html
<a href="https://www.linkedin.com/company/icnaee27" target="_blank" rel="noopener" class="social-link" aria-label="LinkedIn"><svg ...>...</svg></a>
```

Leave the `<svg ...>...</svg>` part, which draws the icon, unchanged.

**To remove an icon you won't use:** delete its whole line, from `<a` to `</a>`. Don't leave an icon that points to `#`: visitors click it and nothing happens.

**To add another network**, such as Facebook, Instagram or YouTube:

1. Copy an existing line and paste it below the others.
2. Change `href` to the new address and `aria-label` to the network's name. Screen readers read the `aria-label` aloud.
3. Replace the `<svg ...>...</svg>` part with that network's icon. Free icons are available at <https://simpleicons.org>: search for the network, click **SVG** to copy the code, then add `width="15" height="15" fill="currentColor"` inside its opening `<svg` tag so it matches the other icons.

### Any other fixed text (menus, buttons, headings)
It is in the `"ui"` block of both configuration files. In the HTML, each text element carries a `data-i18n="key"` attribute that names its entry in `"ui"`.

---

## 4. Viewing the site on your computer

Double-clicking `index.html` does not work, because the browser refuses to load the configuration files from disk. Run a small local server instead. This requires [Node.js](https://nodejs.org).

```
npx http-server -c-1 -p 8080
```

Run it from the site folder, then open <http://localhost:8080>. Add `?lang=en` or `?lang=fr` to the address to choose the language.

---

## 5. Avoiding mistakes

- **Keep the JSON valid.** One missing comma or quote breaks the whole page, and the site then shows only its built-in French fallback text. After editing, paste the file into a JSON validator such as <https://jsonlint.com>, or use an editor that flags errors, such as VS Code.
- Keep `"` straight quotes around names and values. Word processors replace them with curly quotes, so edit the configuration files in a code editor, not in Word.
- **File names are case-sensitive** on most servers. `Programme.pdf` and `programme.pdf` are different files.
- **After uploading, reload with Ctrl+F5.** Browsers keep old copies, so a normal reload may still show the previous version.
