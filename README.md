# Nandin-Erdene Batjargal, DDS: Portfolio (Version 1.0)

A static website: one page (`index.html`) plus photos, a CV and two logo files.
No build step, no framework, no paid services. All paths are relative, so it works
from a folder on your computer and on GitHub Pages.

```
index.html          the whole site (HTML + CSS + JavaScript)
cv/CV.pdf           the CV that "View CV" opens
photos/             all photographs
logo/               Johns Hopkins logos (blue and white versions)
.nojekyll           tells GitHub Pages to serve files as they are
README.md           this file
```

To preview locally: double-click `index.html`. (Google Fonts need an internet connection.)

## How to edit

Open `index.html` in any text editor (VS Code, Notepad, TextEdit in plain-text mode).

- **Section text** (My Story, section headings, the Frost Scholarship line) is plain HTML near the top of the file. Search for the words you want to change.
- **Everything else** lives in the block that starts with `CONTENT: the only part you need to edit`, near the bottom of the file. Each item is a short list in quotes. Keep the quotes, commas and brackets; change only the words inside the quotes.
- A link left as `""` is hidden automatically. A card without `img` shows no photo.
- After any edit, open the page and check it. If something disappears, you probably deleted a quote or comma.

## Section by section

| Section | Where to edit |
|---|---|
| **Homepage text** ("Welcome to my journey.", name, tagline, "DDS · MPH Candidate ’27", buttons) | In the HTML, inside `<section id="home">`. |
| **Homepage portrait** | Replace `photos/portrait.jpg` with a new file of the same name, or change `SITE.portrait`. To move the crop, edit `object-position` in the `.pt img` CSS rule (the two numbers are horizontal % and vertical %). |
| **Orbit entry points** | `NODES`. Each has a label, which orbit it sits on (`o`: 0–2), its position (`t`: 0–360 degrees) and label side (`d`: u/d/r). |
| **View CV** | Replace `cv/CV.pdf` with the new PDF **using the same file name**. It opens in a new tab and can be viewed, downloaded and printed. To use another name or a link, change `SITE.cv`. |
| **Contact and LinkedIn** | `SITE.email`, `SITE.linkedin`, `SITE.github` (leave `""` to hide). |
| **My Story** | Text: inside `<section id="story">`. Photos and captions: `STORY_PHOTOS` (two entries: `src`, `alt`, `caption`). |
| **Experience & Credentials** | Timeline: `TIMELINE` (`d` dates, `t` title, `go` = the project card or section it opens). Credentials list: `GLANCE`. |
| **Scholarships & Honors** | Rows: `HONORS` (year, description). Photo: `GRAD`. The featured Frost Scholarship is in the HTML under `class="frost"`. |
| **Personal Notebook** | `NOTEBOOK`. Each entry becomes a tab. A list page: `{tab:"Name", list:["a","b"]}`. A dated note: `{tab:"Name", date:"December 2026", text:"Your note."}`. Add an entry by copying one line and separating with a comma. |
| **Research, Digital Health, Health Systems & Policy, Leadership & Community** | Each card is one entry in `PROJECTS`; `sec` picks the section (`research`, `digital`, `policy`, `community`). Section intro lines are in `COPY`; the tools line is `TOOLS`. |

### Adding or editing a project card

Copy an existing entry in `PROJECTS` and change it. Fields you can use (all optional except `sec`, `title`, `when`, `summary`):
`background`, `role`, `objectives`, `methods`, `contributions`, `deliverables`, `outcomes`, `lessons`. A field can be text or a list in `[ ]`.

To attach files to a card:

```js
links:[["Policy memo (PDF)","files/memo.pdf"],["Slides","files/talk.pdf"]],
img:"photos/figure.jpg", alt:"Describe the image", caption:"Short caption",
```

Add `natural:true` to show a portrait photo uncropped. Put new files in `photos/` or a new `files/` folder, and keep file names free of spaces.

## Photos

- Put image files in `photos/` and refer to them as `photos/name.jpg` (lowercase, no spaces).
- Use JPG, about 1200–1600 px on the long side, to keep the page fast.
- Always fill in `alt` (a short description) for screen-reader users.

## Publishing on GitHub Pages

1. Create a repository and upload **everything in this folder** (keep the folder structure).
2. Repository **Settings → Pages → Deploy from a branch → main / (root)**.
3. The site appears at `https://<username>.github.io/<repository>/` after a minute or two.

Note: a GitHub Pages site is public to anyone with the link, even if you don't share it. On free GitHub accounts a Pages site cannot be made private. Publish only when you are ready.

## Notes

- The Johns Hopkins University logo in `logo/` is a stand-in for the Bloomberg School logo. Check Hopkins branding guidelines before publishing, and swap the files `jhu-blue.svg` / `jhu-white.svg` (same names) if you get the School's logo.
- The email shown is your Johns Hopkins address; update `SITE.email` if it changes.
- Dark mode, orbit animations and expandable cards need no setup. Animations pause automatically for visitors who prefer reduced motion.
