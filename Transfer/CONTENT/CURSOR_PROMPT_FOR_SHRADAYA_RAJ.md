# Paste to Cursor on your other device (portfolio: Shradaya_Raj)

Open repo `shradaya-raj/Shradaya_Raj` and paste everything below the line.

---

Add a new featured project to my portfolio (https://shradaya-raj.vercel.app/projects).

Conventions: JSON in `data/projects/*.json` (match `webgis-utility-management-system-unified-june-1-2024.json` and `rasuwa-flood-response.json`). Media under `public/images/<folder>/`. Wire into projectLoader / featured list like other 2026 projects.

## Create this file

`data/projects/nepal-document-intelligence-webgis.json`

```json
{
  "slug": "nepal-document-intelligence-webgis",
  "title": "Nepal Document Intelligence & Web GIS",
  "description": "Nepal Government Document Intelligence and Web GIS — upload statistical PDFs (Yearbook, Population Atlas), extract structured Excel, authorize against the source PDF, and map indicators on unsimplified admin boundaries from nation to local level.",
  "fullText": "PROJECT CONTEXT\nNepal’s statistical publications (NSO Yearbooks, Population Atlas, and similar tabular PDFs) hold dense indicators by province, district, and local level, but turning those pages into trusted GIS layers usually means manual retyping and fragile joins. This project builds a single operator spine: Upload PDF → extract structured Excel → Review/Authorize with the source page beside a spreadsheet view → Web GIS choropleth and inspect on official boundaries.\n\nOBJECTIVE\nDeliver a localhost-first Document Intelligence and Web GIS system that:\n1. Works for multiple PDFs (not a single trial file).\n2. Preserves nested headers, units, and clear vs Needs-review status — never invents numbers.\n3. Joins Authorized rows to Spatial_layer without simplifying boundaries.\n4. Lets operators tally Excel against the PDF (sheet view + pdf.js highlights) before Map publish.\n\nMY ROLE\nI directed product architecture and QA as project owner/manager: multi-document store, extract gates (Yearbook titles + generic tabular for Atlas), Authorize UX, Map LOD/roll-up, no-simplify spatial policy, and the path toward packaging and hybrid hosting (Vercel UI + separate API host). Implementation runs on the Desktop runtime with Cursor agents under a locked build ritual (EGM → Ponytail → Impeccable → Playwright).\n\nSYSTEM SPINE\n1. Upload — each PDF becomes an isolated document folder (source.pdf, tables.xlsx, catalog, records).\n2. Extract — Yearbook-style Table N.N titles and Atlas-style generic tabular grids; signed rates split into place vs value.\n3. Review — tables grouped for Needs review / Authorized; Excel-like sheet beside PDF; pdf.js jumps to page and highlights place/value text.\n4. Authorize — server-side status; incomplete rows stay Needs review.\n5. Map — Leaflet choropleth/bubbles; native geography first with roll-up; Inspect for place values; Spatial_layer unsimplified.\n\nKEY CAPABILITIES\n- Multi-document registry with active-document isolation and guard against empty uploads stealing the Map.\n- Population Atlas extract (e.g. 37 sheets) and municipality choropleths (e.g. G3 local-level indicators with hundreds of joined features).\n- Review sheet workspace so operators are not stuck in blank one-row Fix forms.\n- Locked Excel rules (trial Yearbook gold) for nested year headers and units.\n- Agent tooling for build quality; not shipped inside the end-user app.\n\nUSAGE\n- Analysts upload NSO/gov statistical PDFs on the Web shell.\n- Download Excel for offline checks; Review sheet + PDF to authorize.\n- Map Authorized indicators by Nation / Province / District / Municipality / Ward as supported.\n- QGIS consumers can use GeoPackage exports where produced — boundaries must remain full detail (no simplify).\n\nOUTCOMES (DEVELOPMENT)\n- Closed the “empty Map” class of failures when the wrong/empty document was active.\n- Unlocked Atlas-class PDFs beyond Yearbook title gates.\n- Made Authorize usable via sheet+PDF and text highlights on source pages.\n- Established hosting direction: Vercel UI only as a front; FastAPI+GIS+PDF engine on a persistent backend; Docker package for PC install.\n\nCONSTRAINTS AND HONESTY\n- Nepali OCR is not claimed production-ready until Devanagari samples pass.\n- Public internet hosting requires job isolation, rate limits, and a non-Vercel API host.\n- Boundary GeoJSON must never be simplified — owner policy locked.\n\nSTACK\nPython, FastAPI, Leaflet, GeoPandas, PyMuPDF, Camelot/pdfplumber (bake-off ongoing), RapidFuzz, OpenPyXL/pandas, pdf.js, optional Docling/PaddleOCR, QGIS for GPKG verification.\n\nPROJECT VISUALS\nScreenshots and short clips: Upload, Review sheet+PDF highlight, Map choropleth + Inspect, multi-document switch. Place media under /images/nep-gis/.",
  "date": "2026-11-01",
  "tags": [
    "WebGIS",
    "PDF Extraction",
    "FastAPI",
    "Leaflet",
    "GeoPandas",
    "QGIS",
    "Document Intelligence",
    "Nepal Statistics",
    "Choropleth",
    "Python"
  ],
  "featured": true,
  "category": "projects",
  "images": [
    "/images/nep-gis/featured-map-choropleth.webp"
  ],
  "attachments": [
    "/images/nep-gis/featured-map-choropleth.webp",
    "/images/nep-gis/upload-documents.webp",
    "/images/nep-gis/review-sheet-pdf.webp",
    "/images/nep-gis/pdf-highlight.webp",
    "/images/nep-gis/inspect-municipality.webp",
    "/images/nep-gis/demo-upload-to-map.mp4"
  ],
  "dataPointsRaw": "Spine: Upload → Excel → Authorize → Map\nAtlas example: 37 extract sheets; G3 municipality map features ~720 class\nPolicy: Spatial_layer never simplified\nUI: FastAPI + Leaflet; Review sheet + pdf.js\nHosting direction: Vercel front + separate API host; Docker PC package"
}
```

## Media

Create `public/images/nep-gis/`. I will add these exact filenames (webp/mp4):

- featured-map-choropleth.webp (card + hero)
- upload-documents.webp
- review-sheet-pdf.webp
- pdf-highlight.webp
- inspect-municipality.webp
- demo-upload-to-map.mp4

Until media arrives, use temporary placeholders that do not break the build, or skip broken-image layout.

## Wiring

- Ensure `/projects` lists it under **2026** and in Featured if `featured: true`.
- Match existing project detail page behavior for images/attachments/video.
- Do **not** invent metrics beyond `dataPointsRaw`.
- Do **not** claim public production hosting is live.

Commit: `Add Nepal Document Intelligence WebGIS project`
