# Earl Kirby C. Corvera: JSON-Driven Personal Portfolio

**IT 110 Final Project:** JSON-Driven Personal Portfolio Website
**Author:** Earl Kirby C. Corvera, 3rd Year BSIT student, Caraga State University (Ampayon, Butuan City, Philippines)
**Repository:** https://github.com/WuduHek/corvera-earlkirby-portfolio.git
**GitHub Profile:** https://github.com/WuduHek

## Description

A responsive personal portfolio website whose content lives entirely in one JSON file, `data/portfolio.json`. `index.html` holds only the semantic page structure and empty containers. On page load, `js/script.js` fetches the JSON and builds the **Home**, **About**, **Skills & Education**, **Projects**, **Certificates**, and **Contact** sections from it. Adding a project, skill, education entry, or social link is a JSON edit only; no HTML or JavaScript changes are needed.

The design uses a Discord-inspired dark theme by default (`#36393f` / `#2f3136` / `#202225` dark gray backgrounds with `#5865f2` blurple accents) and preserves the original light theme (`#f8f6fd` / white with `#0d0a14` text and `#6d28d9` / `#7c3aed` accents).

- **Sidebar navigation** on desktop that becomes a top bar on tablets and a slide-in drawer on phones.
- **Split hero:** name, role, summary, quick actions, and key facts on the left; the portrait over a large outlined monogram on the right.
- **Asymmetric skills and education band:** skills as an editorial list of rows next to a narrower education timeline card.
- **Project showcase:** filter chips and search; the first visible project is featured full width; each project opens a details dialog with the full description, scope, and technologies.

## Technologies

- **HTML5:** semantic elements (`header`, `nav`, `main`, `section`, `article`, `figure`, `footer`, `dialog`)
- **CSS3:** custom properties, Flexbox, CSS Grid, media queries, `prefers-reduced-motion`
- **Vanilla JavaScript (ES6+):** `fetch()`, `async`/`await`, `try`/`catch`, DOM rendering, native `<dialog>`, `localStorage`
- **JSON:** the single source of portfolio content

No frameworks, no external CSS or JS libraries, and no external fonts.

## Folder structure

```
corvera-earlkirby-portfolio/
├── .gitignore
├── index.html
├── README.md
├── css/
│   └── style.css
├── js/
│   └── script.js
├── data/
│   └── portfolio.json
└── images/
    ├── profile.jpg
    ├── roomsync.png
    ├── pocketly.png
    └── certificates/
        ├── htmlcert.jpg
        ├── htmlcert.pdf
        ├── csscert.jpg
        ├── csscert.pdf
        ├── jscert.jpg
        └── jscert.pdf
```

All paths are relative (`data/portfolio.json`, `images/...`), so the site works on a GitHub Pages project subpath.

## JSON structure

| Key | Type | Contents |
| --- | --- | --- |
| `personalInfo` | object | `name`, `shortName`, `initials` (for the monogram), `title`, `summary` (array of paragraphs), `facts` (array of `{label, value}`), `email`, `profileImage`, `profileImageAlt`, `contactNote` |
| `socialLinks` | array | `{ platform, label, url, icon }`; `icon` is one of `code`, `repo`, `email`, `web`, `person`, `phone`, `link` |
| `skills` | array | `{ category, items: [] }` |
| `education` | array | `{ institution, degree, location, startYear, endYear, status, details: [] }` |
| `projects` | array | `{ title, category, status, statusTone, summary, description, highlights: [], image, imageAlt, imageFit, technologies: [], link, linkLabel }` |

`statusTone` is `"done"` or `"progress"`. Leave `link` omitted when a project is not yet deployed, and leave `image` empty (`""`) until a preview screenshot is ready.

## Running locally

Browsers block `fetch()` on pages opened directly from a folder (`file://`), so use a local server:

- **VS Code:** install the Live Server extension, right-click `index.html`, and choose **Open with Live Server**.
- **Python:** run `python -m http.server 8000` in this folder, then open http://localhost:8000.

## Deploying to GitHub Pages

1. Push the contents of this folder to `https://github.com/WuduHek/corvera-earlkirby-portfolio.git` so `index.html` sits at the root of the repository.
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then click **Save**.
3. Wait a minute or two, then open the published GitHub Pages URL (`https://WuduHek.github.io/corvera-earlkirby-portfolio/`).

**Notes:**
- GitHub Pages file names are case-sensitive: match `images/...` filenames in `data/portfolio.json` exactly.
- Validate `data/portfolio.json` before pushing (for example, with `python -m json.tool data/portfolio.json`).
