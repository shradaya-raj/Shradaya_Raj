# Portfolio pack — Nepal Document Intelligence & Web GIS

**For:** https://shradaya-raj.vercel.app/projects  
**Repo to edit:** `shradaya-raj/Shradaya_Raj`  
**Add as:** `data/projects/nepal-document-intelligence-webgis.json` + media under `public/images/nep-gis/`  
**Year:** 2026 · **Featured:** recommended `true`

---

## 1. Card blurb (description)

Nepal Government Document Intelligence and Web GIS — upload statistical PDFs (Yearbook, Population Atlas), extract structured Excel, authorize against the source PDF, and map indicators on unsimplified admin boundaries from nation to local level.

---

## 2. Tags

```
WebGIS
PDF Extraction
FastAPI
Leaflet
GeoPandas
QGIS
Document Intelligence
Nepal Statistics
Choropleth
Python
```

---

## 3. Full project JSON (paste into portfolio)

Save as: `data/projects/nepal-document-intelligence-webgis.json`

```json
{
  "slug": "nepal-document-intelligence-webgis",
  "title": "Nepal Document Intelligence & Web GIS",
  "description": "Nepal Government Document Intelligence and Web GIS — upload statistical PDFs (Yearbook, Population Atlas), extract structured Excel, authorize against the source PDF, and map indicators on unsimplified admin boundaries from nation to local level.",
  "fullText": "PROJECT CONTEXT\nNepal’s statistical publications (NSO Yearbooks, Population Atlas, and similar tabular PDFs) hold dense indicators by province, district, and local level, but turning those pages into trusted GIS layers usually means manual retyping and fragile joins. This project builds a single operator spine: Upload PDF → extract structured Excel → Review/Authorize with the source page beside a spreadsheet view → Web GIS choropleth and inspect on official boundaries.\n\nOBJECTIVE\nDeliver a localhost-first Document Intelligence and Web GIS system that:\n1. Works for multiple PDFs (not a single trial file).\n2. Preserves nested headers, units, and clear vs Needs-review status — never invents numbers.\n3. Joins Authorized rows to Spatial_layer without simplifying boundaries.\n4. Lets operators tally Excel against the PDF (sheet view + pdf.js highlights) before Map publish.\n\nMY ROLE\nI directed product architecture and QA as project owner/manager: multi-document store, extract gates (Yearbook titles + generic tabular for Atlas), Authorize UX, Map LOD/roll-up, no-simplify spatial policy, and the path toward packaging and hybrid hosting (Vercel UI + separate API host). Implementation runs on the Desktop runtime with Cursor agents under a locked build ritual (EGM → Ponytail → Impeccable → Playwright).\n\nSYSTEM SPINE\n1. Upload — each PDF becomes an isolated document folder (source.pdf, tables.xlsx, catalog, records).\n2. Extract — Yearbook-style Table N.N titles and Atlas-style generic tabular grids; signed rates split into place vs value.\n3. Review — tables grouped for Needs review / Authorized; Excel-like sheet beside PDF; pdf.js jumps to page and highlights place/value text.\n4. Authorize — server-side status; incomplete rows stay Needs review.\n5. Map — Leaflet choropleth/bubbles; native geography first with roll-up; Inspect for place values; Spatial_layer unsimplified.\n\nKEY CAPABILITIES\n- Multi-document registry with active-document isolation and guard against empty uploads stealing the Map.\n- Population Atlas extract (e.g. 37 sheets) and municipality choropleths (e.g. G3 local-level indicators with hundreds of joined features).\n- Review sheet workspace so operators are not stuck in blank one-row Fix forms.\n- Locked Excel rules (trial Yearbook gold) for nested year headers and units.\n- Agent tooling for build quality; not shipped inside the end-user app.\n\nUSAGE\n- Analysts upload NSO/gov statistical PDFs on the Web shell.\n- Download Excel for offline checks; Review sheet + PDF to authorize.\n- Map Authorized indicators by Nation / Province / District / Municipality / Ward as supported.\n- QGIS consumers can use GeoPackage exports where produced — boundaries must remain full detail (no simplify).\n\nOUTCOMES (DEVELOPMENT)\n- Closed the “empty Map” class of failures when the wrong/empty document was active.\n- Unlocked Atlas-class PDFs beyond Yearbook title gates.\n- Made Authorize usable via sheet+PDF and text highlights on source pages.\n- Established hosting direction: public UI on Vercel only as a front; FastAPI+GIS+PDF engine on a persistent backend; Docker package for PC install.\n\nCONSTRAINTS AND HONESTY\n- Nepali OCR is not claimed production-ready until Devanagari samples pass.\n- Public internet hosting requires job isolation, rate limits, and a non-Vercel API host.\n- Boundary GeoJSON must never be simplified — owner policy locked.\n\nSTACK\nPython, FastAPI, Leaflet, GeoPandas, PyMuPDF, Camelot/pdfplumber (bake-off ongoing), RapidFuzz, OpenPyXL/pandas, pdf.js, optional Docling/PaddleOCR, QGIS for GPKG verification.\n\nPROJECT VISUALS\nScreenshots and short clips: Upload, Review sheet+PDF highlight, Map choropleth + Inspect, multi-document switch. Place media under /images/nep-gis/ as listed in the portfolio pack.",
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

Adjust `date` if you want a precise milestone day. Convert screenshots to `.webp` if that matches other projects.

---

## 4. Media shot list (capture on Desktop `http://127.0.0.1:8080`)

Put files in portfolio repo: `public/images/nep-gis/`

| File | What to capture | Tips |
|------|-----------------|------|
| `featured-map-choropleth.webp` | Map tab, Atlas G3 or T1.3 choropleth, Nepal full extent | Clean theme; legend visible |
| `upload-documents.webp` | Documents list + Upload | Show multi-doc / active badge |
| `review-sheet-pdf.webp` | Review: table list + sheet grid + PDF pane | Table 1.2 or Atlas G* |
| `pdf-highlight.webp` | PDF with yellow highlights on place/value | After row select |
| `inspect-municipality.webp` | Inspect card with place name + value | Municipality LOD |
| `demo-upload-to-map.mp4` | 45–90s screen recording | See script below |

**Optional:** `theme-forest.webp`, `excel-download.webp`, `empty-map-cta.webp`

### Video script (~60–90s)

1. Documents → active Yearbook/Atlas (3s)  
2. Upload or switch document (5s)  
3. Review → open a table → sheet + PDF; select rows → highlights (25s)  
4. Authorize one clear row (10s)  
5. Map → dataset → Municipality/District → Apply → click Inspect (25s)  
6. End card: “Upload → Excel → Authorize → Map” (5s)  

Narration (optional VO): “From government PDF to authorized Web GIS without inventing numbers.”

---

## 5. Objectives / usage (short bullets for UI if needed)

**Objectives**
- Cut manual retyping of NSO tables into GIS  
- Keep audit trail: PDF page ↔ Excel ↔ Authorized ↔ Map  
- Support Yearbook and Atlas-class PDFs in one product  

**Who uses it**
- GIS / statistics analysts, NSO-style operators, project teams verifying indicators  

**How they use it**
1. Upload PDF  
2. Download or Review Excel vs PDF  
3. Authorize clear rows  
4. Map and Inspect  

---

## 6. Cursor prompt for your other device (portfolio repo)

Open `Shradaya_Raj` and paste:

```
Add a new featured project to my portfolio (https://shradaya-raj.vercel.app/projects).

Repo conventions: JSON in data/projects/*.json (see webgis-utility-management-system-unified-june-1-2024.json and rasuwa-flood-response.json). Media under public/images/<folder>/. Wire into projectLoader / featured list like other 2026 projects.

Create:
1) data/projects/nepal-document-intelligence-webgis.json
   — Use the full JSON from the companion pack docs/PORTFOLIO_NEP_GIS_PROJECT.md (section 3). featured: true. Year 2026.

2) public/images/nep-gis/ placeholders OR wire paths listed in that JSON.
   I will drop real screenshots/video with these exact filenames:
   featured-map-choropleth.webp, upload-documents.webp, review-sheet-pdf.webp,
   pdf-highlight.webp, inspect-municipality.webp, demo-upload-to-map.mp4

3) Ensure /projects lists it under 2026 and Featured carousel if applicable (src/lib/featuredProjects.ts / projectLoader).

4) Do not invent metrics beyond dataPointsRaw in the JSON. Do not claim public production hosting is live.

Match existing visual/style of project detail pages. Commit with message: Add Nepal Document Intelligence WebGIS project.
```

---

## 7. What you must do before Cursor on the other device

1. Capture the screenshots + video on Galli-Maps (names above).  
2. Copy this file or the JSON onto that machine.  
3. Run the Cursor prompt on `Shradaya_Raj`.  
4. Drop media into `public/images/nep-gis/`.  
5. Deploy Vercel — confirm https://shradaya-raj.vercel.app/projects shows the card.

---

## 8. Do not claim on the portfolio

- Public anyone-can-use hosting already live  
- Nepali OCR production-perfect  
- Boundaries simplified (say the opposite: **unsimplified Spatial_layer**)  
- That the cloud companion repo is the product runtime  
