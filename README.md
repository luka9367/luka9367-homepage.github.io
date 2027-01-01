# Jiaxu Fan — Academic Homepage

Source for [luka9367.github.io/luka9367-homepage.github.io](https://luka9367.github.io/luka9367-homepage.github.io/).

A single-page academic homepage in the classic **AcademicPages / Minimal Mistakes** tradition: white paper, system typography, a sticky profile sidebar, light-blue underlined links, and thumbnail-led publication and project entries. Hand-written HTML/CSS/JS, local assets, no analytics, no build step and no external requests.

## Structure

```text
.
├── index.html                  # all page content
├── 404.html                    # static not-found page
├── .nojekyll                   # serve files as-is (no Jekyll build)
└── assets/
    ├── css/style.css           # layout, typography, responsive rules
    ├── js/main.js              # top-right menu toggle
    ├── img/
    │   ├── profile.jpg         # circular sidebar portrait
    │   ├── cuhk-sz-crest.png   # CUHK-SZ crest
    │   ├── logos/cumt-seal.png # CUMT seal
    │   └── pubs/*.svg          # publication / project thumbnails
    ├── fonts/                  # used by cv.html only
    └── files/
        ├── Jiaxu_Fan_CV.pdf    # one-page CV
        └── cv.html             # print-ready CV source (Print → Save as PDF)
```

## Preview locally

```bash
python -m http.server 8137
# open http://127.0.0.1:8137/
```

Use a local HTTP server rather than opening `index.html` directly so that relative paths and the menu behave consistently.

## Editing

- **Bio, news, education, experience, publications, projects, awards:** edit `index.html`; sections are marked by headings (`About Me`, `News`, `Education`, `Experience`, `Selected Publications`, `Selected Projects`, `Selected Awards`).
- **Layout and colours:** edit `assets/css/style.css`. On screens ≥ 1280 px the layout uses the classic 1280 px canvas (190 px sidebar + 74 px gap + 770 px content column); mobile switches to a compact profile header at ≤ 900 px.
- **Publications / projects:** each entry is a two-column row — a 210 × 125 thumbnail (`assets/img/pubs/…`) on the left and title, authors, venue, links, and optional description on the right. Add a new `.pub-item` block and a matching SVG/PNG thumbnail.
- **Thumbnails:** the five SVGs in `assets/img/pubs/` are self-contained (text, diagrams, and metrics live inside the SVG). Replace them with real paper figures when available.
- **CV:** edit `assets/files/cv.html`, open it at `/assets/files/cv.html`, click **Print / Save as PDF** (A4, margins none, background graphics on), and replace `assets/files/Jiaxu_Fan_CV.pdf`.
- **Portrait:** replace `assets/img/profile.jpg` with a square crop; CSS clips it to a circle.

## Deployment

The site is static. Push to `main` with GitHub Pages configured to deploy from the repository root; `.nojekyll` serves the files directly. All internal links are relative, so the site also works if the repository is renamed to `luka9367.github.io`.

## Notes

- Update the absolute canonical / Open Graph URLs in `index.html` if the repository or custom domain changes.
- The ISIT manuscript is listed as *in preparation*; no public PDF is linked. The journal paper links to its DOI and Springer page; LabCanvas links to GitHub.
- The design follows the structure and visual language of classic academic homepages (e.g. Runsen Xu, Yutian Chen, Manyuan Zhang, Chen Tang), while all text, images, code and thumbnails here are original to this repository.
