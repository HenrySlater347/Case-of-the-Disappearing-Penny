# The Case of the Disappearing Penny

A scrolling D3 story about currency debasement (Rome, Celtic Britain, Ptolemaic Alexandria, Tudor London, and the US dollar), plus an explorer page called the Evidence Room.

## What's new in this version

- **Test-audience feedback applied** (story page): a new cold-open hook at the last penny (12 Nov 2025) that explains the title honestly (production ended; about 114 billion pennies are still legal tender) and asks the question of the piece; the same three beats (the coin, the pressure, the cut) shown for every case; the word "debasement" held back until the red string names it; modern inflation framed as "the same pattern," not debasement, with its own 1965/1971 beat and a one-card Song China bridge; the Fed's 2% target separated from runaway collapse; late Roman figures shown as ranges with the reason given; a fuller source list (University of Oregon Klio tables, St. Louis Fed, US Mint).
- **New outro**: lands back on the reader's own pennies, names the pattern, and ends on recognition rather than gloom, with no money advice.
- **Evidence Room rebuilt** as nine exhibits, each proving one turn in the case (motive, method, reliability, pattern, recovery, the turn to modern money, the penny's cost, two kinds of inflation, and a personal calculator), plus the full ledger.
- **Design annotations removed** from both pages.
- **Coins re-textured**: every coin is now drawn as struck metal (grain, lathe lines, bevelled rim, shine). Lost value shows as dulled, toned metal rather than spots.
- **The verdict is a connected scatterplot**: each case's start, lowest point and last record, placed by years since the case opened and share of value kept.
- **Final punch, "Pass it down"**: Rome's and Washington's coins handed down one 25-year generation at a time, ending on a coin not yet struck.

## Files

| File | What it is |
|---|---|
| `index.html` | The scrolling story (home page) |
| `explore.html` | The Evidence Room explorer |
| `common.js` | Shared data (including the US nominal and real spending series), colour palette and coin/chart drawing code used by both pages |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |
| `data/` | The original source spreadsheets, kept for reference (the pages don't load them; the figures are in `common.js`) |

D3 v7.8.5 loads from cdnjs and the fonts (Cinzel, Special Elite, Crimson Pro) from Google Fonts, so there is nothing to install or build.

## Publish on GitHub Pages

1. Create a new repository on GitHub (for example `disappearing-penny`).
2. Upload everything in this folder to the repository root, including the hidden `.nojekyll` file. On the repo page: **Add file → Upload files**, drag the folder contents in, then **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose the `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/disappearing-penny/`.

## Editing the text

All narrative text is written. Open `index.html` (story) or `explore.html` (explorer intros) in any text editor to revise the paragraphs inside the cards, prologue, epilogue and summaries. Every figure in the text is drawn from the case files in `data/` or the sources listed on the page.

## Preview locally

Opening `index.html` directly works in most browsers. If anything doesn't load, run a small local server from this folder:

```
python3 -m http.server 8000
```

then visit `http://localhost:8000`.


## About page

`about.html` is the investigator page, linked from the colophon on the main page and the Evidence Room footer. Its portrait lives in `images/investigator.jpg`.
