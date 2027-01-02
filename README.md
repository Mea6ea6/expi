<div align="center">
  <img src="images/x-icon/x-icon.svg" width="88" alt="EXPI logo">

# EXPI
**Layout of a startup and vacancy board with project filters and auth pages.**

[![Live demo](https://img.shields.io/badge/Live%20demo-open-111827?style=for-the-badge)](https://mea6ea6.github.io/expi/)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](#tech-stack) [![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](#tech-stack) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](#tech-stack) [![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)](#tech-stack) [![BEM](https://img.shields.io/badge/BEM-naming-444?style=flat)](#tech-stack)

<img src="docs/screenshots/home-desktop.png" width="720" alt="EXPI: startups page">
</div>

## About
A layout practice project (Yandex Practicum course) for a fictional platform where startups publish projects and open vacancies. Three pages are built from a design mockup: the startups list and two authentication pages. There is no backend: the data is static and the forms do not submit. Some demo card texts are in Russian.

## Screenshots
| Startups | Filters (stack dropdown open) |
| --- | --- |
| <img src="docs/screenshots/home-desktop.png" width="420" alt="Startups page"> | <img src="docs/screenshots/filters-desktop.png" width="420" alt="Filters panel with open dropdown"> |

| Log in | Sign in (registration) |
| --- | --- |
| <img src="docs/screenshots/log-in-desktop.png" width="420" alt="Log in page"> | <img src="docs/screenshots/sign-in-desktop.png" width="420" alt="Sign in page"> |

## Features
- `index.html`: header navigation (Projects, Vacancies, Employers, Study), "Startups" heading with tab buttons, filter sidebar and a list of project cards with company info, tags, open vacancies and a star button
- Filters: type and participation chips, Offline / Hybrid / Online checkboxes, "Stack" and "Languages" dropdowns (open and close with vanilla JS, `pages/index.js`), start-date input
- `log-in.html` and `sign-in.html`: forms with email / password (and name) fields, length limits, Google and Facebook buttons, links between the two pages
- Desktop layout only: there are no media queries, so the pages are not adaptive to phones. Filtering itself is not implemented

## Tech stack
- HTML5, CSS3, BEM class naming, CSS variables
- Self-hosted fonts (Inter, Inter Tight, PP Monument Extended)
- Vanilla JavaScript (dropdowns)
- Git

## Project structure
```
index.html, log-in.html, sign-in.html
pages/         # index.css, auth.css, index.js
variables/     # CSS custom properties
vendor/        # normalize.css, fonts
images/        # icons, company logos, favicon
docs/          # README screenshots
```

## Getting started

No build step: it is plain static files.

```bash
git clone https://github.com/Mea6ea6/expi.git
cd expi
# open index.html in a browser, or serve the folder:
npx serve .
# alternative: python3 -m http.server 8000
```

## Notes
Educational project. Brand names and logos belong to their owners.

## License
MIT, see [LICENSE](LICENSE).
