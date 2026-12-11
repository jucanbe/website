# OEG website — Design 01-c: Editorial in the logo colours, with news and events

**The version we are working on (2026-12-09).** It is design 01-b with these changes on the front page:

- **Width:** the content is never wider than 1520 px; on wider screens the margins grow.
- **The team:** one row of eight photos, then the number of people in each group.
- **Latest news (3) and events (2)** replace "Where we are": the address is already in the footer.
- **Current projects:** chosen in `content/{es,en}/pages/home.md` (`projects:`), so that each language shows projects described in that language.
- **Publications:** the main page shows an index of years (with the number of publications of each) and a search over all of them, whose results appear only while searching; each year has its own page (`/es/publications/2008/`). Code: `pubYearIndex`, `publicationIndex` and `publicationYear` in `lib/kit.mjs`; the year pages are added in `lib/site.mjs`.
- **2026-12-11:**
  - **Front page:** news and events moved to the first column (in place of the loose illustration); "The OEG in figures" was then removed.
  - **Results:** three cards (technologies by category, ontologies, publications per year as a bar chart), without the resources list.
  - **Join us:** the page is in two columns (how to join | open and five previous offers); the duplicated PhD block is removed; all offers are on `/opportunities/archive/`.
  - **Contact:** one screen (address | how to get here | campus map), no repeated images.
  - **News dates:** every news item has a date in `data/news.csv` (`date`), and `date_source` says how it was found. When only the year is known, the date is 1 January.
- **Inherited text fixes:** the presentation no longer repeats the subtitle; "dos cientos" → "doscientos"; "ingeniería Ontológica" → "ingeniería ontológica".

What follows describes design 01-b, on which it is based.


The same site as design 01 (same structure, content and one-screen front page) on white, in the two colours of the official OEG logo:

- **Blue `#236cb5`:** structure, titles of sections, links, the main button, the illustrations.
- **Red `#ee2c31`:** what must stand out: the open-positions box, the current page in the menu, the accents of the illustrations.
- **Red text:** uses `#c4161c` (6.0:1 on white), because the logo red is only 4.2:1, below the 4.5:1 needed for small text.
- **Text:** navy `#102a47`; soft panels `#eef4fb`; the open-positions box `#fdf1f1`.

**This folder is self-contained**, like design 01:

```bash
npm install
```

```bash
npm run build
```

```bash
npm run serve
```

The site is then at http://localhost:8107/.

It is a copy of design 01 made on 2026-12-09. Only these differ:

- `src/styles.css` (palette);
- `build.mjs` and `package.json` (name `editorial-b`, port 8106);
- `src/templates.mjs` (art folder);
- `images/generated/editorial-b/`: the illustrations of 01, recoloured.

Content edits made in one copy do not reach the other.

People's photos are shown as they are (in colour; some original photos are black and white). Design 01 shows them in greyscale.

## Publishing on GitHub Pages

This folder works as a repository on its own. `.github/workflows/pages.yml` builds the site and publishes it.

1. Create an empty repository on GitHub, for example `oeg-web`.
2. Upload the contents of this folder (not the folder itself) to its `main` branch. `node_modules/` and `dist/` stay out, through `.gitignore`.
   ```bash
   cd oeg_onepage_editorial_c
   git init -b main
   git add .
   git commit -m "OEG website, design 01-c"
   git remote add origin https://github.com/<user>/oeg-web.git
   git push -u origin main
   ```
3. On GitHub: **Settings › Pages › Build and deployment › Source: GitHub Actions**.
4. The workflow runs on every push to `main`, by hand from the **Actions** tab, and every day at 05:00 UTC (so offers close when their deadline passes). Each run:
   - installs the dependencies (`npm ci`);
   - validates the data;
   - builds the site with the right prefix (`/oeg-web/` for a project site, `/` for `<user>.github.io` or a custom domain);
   - checks every internal link;
   - publishes `dist/`.
5. The site is at `https://<user>.github.io/oeg-web/`.

To try the same build locally:
```bash
npm ci
npm run build -- --base=/oeg-web/
npm run check-links -- --base=/oeg-web/
```

## Data from the group CV (November 2026)

On 2026-12-11 the content was brought up to date with the OEG group CV ("CV Grupo_personal", November 2026). Everything taken from it says so on the page ("Datos del CV de grupo del OEG (noviembre de 2026)").

- **People** (`data/people.csv`, `data/people_groups.csv`):
  - 13 people added: Juan Cano de Benito, Héctor Sánchez San Blas, 3 support staff, 4 PhD students, and 4 master's and undergraduate students. The last ones are in a new group, "Estudiantes de máster y grado".
  - Professors' positions follow the CV ([CU], [TU], [PPL], [AD]), and they are sorted by surname, as in the CV.
  - Six people moved to the PhD students, where the CV lists them: Jorge Martín Izquierdo, Edmundo Mori, Adrián Vargas, Pablo Torija, Camilla Roveri and Esteban González.
  - Name fixes: "LCamilla" → Camilla Roveri, and Meem Arafat → Meem Arafat Manab.
  - The CV does not list these people, who are kept as they were: Esteban García Cuesta, Andrea Cimmino, Diego Conde, Lucía Sánchez González, Victoria Saura, Paula Marina Blanco, Katherine Corredor, Daniel Peña, Marina Pindado, Jhon Rueda and Cristina Sandobal.
- **Projects** (`data/projects.csv` gains the columns `start`, `end` and `reference`):
  - 71 projects with details: title, reference, funder, dates, PI linked to their profile, and participants. They come from the detailed list of the last five years.
  - The status is computed from `end`: a project is current until its last day.
  - 33 projects that the CV only names, with their reference:
    - those from older calls are marked as completed;
    - those from 2019 onwards, with no dates, appear under "Otros proyectos recientes".
  - The inherited projects that were marked as current (CLARITY, MobileAge, TheyBuyForYou…) are not among the CV's current projects and are now completed.
- **Publications** (`data/publications.csv` gains `citation` and `source`):
  - 248 references from 2020 to 2026, kept as the CV writes them; 2 exact duplicates were dropped.
  - The year comes from the reference itself when it gives one, otherwise from the CV's heading.
  - The type (article, conference, chapter, other) is a guess from the text.
- **New pages:**
  - Resultados › Tesis doctorales (`data/theses.csv`, 48 theses).
  - Resultados › Registros de software (`data/software.csv`, 51 registrations). Each one links to its technology page when one exists.
- **Sobre el OEG:**
  - the standardization section, which was empty, now has the CV's table of bodies and groups;
  - a new "Historia" section covers the group's founding, milestones, partner companies and universities, visiting researchers and the events it organised.
- **Resultados:** the cards no longer show counts.

## Publications from Google Scholar (December 2026)

The group CV only lists some publications, so on 2026-12-11 the Google Scholar profiles of the current members were read: 42 profiles, 1,558 titles from 2014 on.

- **Profiles:** the Scholar search "ontology engineering group", plus searches by name for members whose profile does not mention the group. Profiles of former members were not used.
- **Added:** 1,264 titles that were not on the site. Each one has its title, authors (Scholar shortens long lists with "…") and venue, and `source` = `scholar` in `data/publications.csv`.
- **Left out:**
  - titles without a year (47);
  - titles already on the site (199), counting as the same title any whose first 45 letters match, so subtitle and punctuation differences do not add a duplicate;
  - titles shorter than 15 letters (12).
- **Type:** guessed from the venue. arXiv, Zenodo and similar are "Otro".
- **Not checked one by one:** Scholar profiles also hold work from other institutions, preprints of later papers, and reports. These need a review by hand.
