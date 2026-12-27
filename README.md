# Francisco Velarde | Engineering Physics Portfolio

[Visit the portfolio](https://f-velarde.github.io/) · [LinkedIn](https://www.linkedin.com/in/f-velarde/) · [GitHub profile](https://github.com/f-velarde) · [ORCID iD](https://orcid.org/0009-0004-9150-9239)

I'm an Engineering Physics student from Panama at Tecnológico de Monterrey, interested in numerical modeling, optics, remote sensing and scientific computing. This repository contains the source files for my personal portfolio.

## What you'll find

- **Engineering projects** — selected academic collaborations and technical case studies, with methods, results and supporting visual evidence.
- **Research interests** — proposed studies in stellar spectroscopy, comet spectroscopy and Earth observation.
- **Experience and community engagement** — student leadership, volunteering and technical skills.
- **Academic credentials** — my public CV, scholarships and other academic milestones.

Simulated results and preliminary assessments are labeled as such. Research proposals are presented as future directions, not completed publications.

## How the site is built

The portfolio is a static website built with HTML, CSS, vanilla JavaScript and JSON data. It uses responsive layouts, expandable case studies, dynamic project filters and optional ambient audio.

No framework or build step is required.

```text
f-velarde.github.io/
├── index.html          # Layout, styles and interactive behavior
├── projects.json       # Project descriptions, methods and evidence
├── research.json       # Research questions, approaches and data sources
├── credentials.json    # CV and academic credentials
└── assets/
    ├── images/         # Profile and other site images
    ├── projects/       # Selected project figures
    └── documents/      # Public documents
```

### Preview locally

Run this command from the repository root:

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000). Serving the project through HTTP ensures the external JSON catalogs can be loaded by the browser.

### Updating the portfolio

Add or update project entries in `projects.json`, research proposals in `research.json`, and credentials in `credentials.json`. Keep relative document and image paths consistent with the repository's asset folders.

Only selected material intended for public display should be included in the repository. Industrial partners' names and project evidence are included for academic context; they do not imply endorsement.

## Contact

For questions about my academic projects, research interests or potential collaborations, you can reach me through [LinkedIn](https://www.linkedin.com/in/f-velarde/).
