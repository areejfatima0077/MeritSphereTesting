# MeritSphere

Admission guidance for Pakistani undergraduate applicants: enter your marks, see your aggregate, compare it with past closing merit, and explore and compare programs.

Plain HTML, CSS and JavaScript. No build step, no installs.

## Run it in Visual Studio Code

1. Open this folder in VS Code (`File > Open Folder…` and choose **Merit Sphere**).
2. Install the **Live Server** extension (VS Code will suggest it).
3. Right-click `index.html` and choose **Open with Live Server**.

You can also double-click `index.html`. Everything works offline. Only the optional hero photo needs internet (see `assets/images/README.md`).

## Folder structure

```
Merit Sphere/
├── index.html                      Entry point (loads the styles and scripts in order)
├── README.md
├── css/                            Stylesheets — load order matters (00 → 08)
│   ├── 00-fonts.css                Inter font, embedded so it always loads
│   ├── 01-tokens-and-base.css      Colours, radii, reset, base elements
│   ├── 02-shell-and-components.css Header, footer, cards, tags, tables, form controls
│   ├── 03-page-patterns.css        Page headers, form grid, recommendation rows, details view
│   ├── 04-typography.css           The type scale and text colours used everywhere
│   ├── 05-landing-and-academic-form.css  Landing hero and the Academic Details workspace
│   ├── 06-controls-and-home-link.css     Segmented controls, university dropdown, Home link
│   ├── 07-landing-sections.css     Landing sections below the hero
│   └── 08-results.css              My Results & Chances
├── js/
│   ├── app.js                      Screens, routing, calculations, filters, comparison
│   └── data/
│       └── universities.js         Sample programs, formulas and closing-merit figures
├── assets/
│   └── images/                     Drop hero.jpg here to use your own hero photo
├── docs/
│   └── DESIGN-NOTES.md             Colours, type scale and component conventions
└── .vscode/
    └── extensions.json             Recommends Live Server
```

## Screens

Routes use the URL hash, so they work with any static server.

| Route | Screen |
| --- | --- |
| `#/navigator` | Landing page (hero, how it works, what you can do, reading results) |
| `#/smartcheck` | Your Academic Details — the single input form |
| `#/results` | Your Admission Chances — aggregate, eligibility, ranked results, simulator and data notes |
| `#/university/<id>` | University details (opens from any result) |
| `#/calculator` | Marks Needed Calculator |
| `#/explore` | Explore & Compare (filters, up to five programs side by side) |

Smart Check inputs, shortlist and comparison choices are kept in the browser (`localStorage`).

## Where things live

- **Change the programs or figures:** `js/data/universities.js`
  - `RES` — programs shown on My Results & Chances
  - `EX` — programs shown on Explore & Compare
  - `CALC` — targets for the Marks Needed Calculator
- **Calculations:** `agg()`, `fit()` and `cm()` in `js/app.js`. Safe is 3 or more points above last year's closing merit, Target is from 2 below to 3 above, Reach is more than 2 below.
- **Colours and spacing:** `css/01-tokens-and-base.css`
- **Text sizes and weights:** `css/04-typography.css`

## Important: sample data

All universities, closing-merit figures, fees, formulas, scholarship details and the "Verified Official Archive Data" note are **illustrative placeholders** carried over from the original design. Some figures are inconsistent between screens (for example the Explore aggregate differs from the Results aggregate for the same program). Replace them with verified data before real students rely on them. Percentages shown as "Chance of Admission" are indicative sample values, not predictions.
