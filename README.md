# Vignesh E — Senior Data Engineer Portfolio

Premium 3D portfolio website for **Vignesh E**, Senior Data Engineer at Infosys.

Building end-to-end pipelines: **SAP ECC → Microsoft Fabric**, medallion architecture, SCD Type 2, star schema, semantic models, and Power BI insights in Direct Lake mode.

**Live site (GitHub Pages):** https://vignesh3384.github.io/Vignesh-Portfolio/

## Project structure

```
Vignesh-Portfolio/
├── index.html            # Markup only — links the CSS/JS below
├── css/
│   └── style.css         # All styles (incl. medallion explorer)
├── js/
│   ├── main.js           # Site logic: animations, email compose, copy-email,
│   │                     # live experience counter, résumé download
│   └── vendor/
│       └── three.min.js  # Three.js bundle (vendored, exact build used by the site)
├── assets/
│   ├── images/           # Profile photo (see assets/README.md)
│   └── Vignesh-E-Senior-Data-Engineer-Resume.pdf
├── .gitignore
└── README.md
```

> Note: the profile photo and résumé PDF are currently embedded as data URIs
> (photo in `index.html`, résumé in `js/main.js`) because binary files could
> not be pushed through the upload tool used to publish this repo. See
> `assets/README.md` for how to switch to real files.

## Tech Stack Proficiency

| Skill | Level |
|---|---|
| Microsoft Fabric | Expert |
| SQL | Expert |
| Azure Data Factory | Expert |
| PySpark | Advanced |
| Python | Intermediate |
| Azure DevOps | Intermediate |

## Experience

- **Infosys** — Senior Data Engineer (Nov 2026 – Present)
- **MSC Technology India** — Data Engineer (Apr 2021 – Nov 2026)

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Contact

vignesh7368@gmail.com
