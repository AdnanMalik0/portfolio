# Project Track

This file is the running handoff log for the portfolio project.

Rule:
- Update this file after every meaningful project change.
- Keep the latest status, latest change, and known gaps clear enough for another AI tool to continue from here without re-discovery.

## Current Project State

- Project type: static portfolio website
- Main files: `index.html`, `assets/css/style.css`, `assets/js/main.js`, `assets/js/project-note-content.js`
- Version control status: Git is initialised locally on `main`, the current `origin` remote is `git@github.com:AdnanMalik0/portfolio.git`, and the branch has been pushed to GitHub
- Current site status: portfolio structure is built and populated with real content
- Hero status: headline, page title, and Open Graph/Twitter titles are aligned to `Data Engineering · Applied ML & Analytics`; hero bio says 6+ years building cloud data solutions and pipelines alongside applied ML and Power BI delivery, with platform specifics kept in the stats and metadata; hero stats use a compact, left-aligned responsive 2×2 grid (`6+ Years Experience`, `Data Engineering — Databricks · ADF · BigQuery`, `Multi-Cloud`, `BI Platforms`), with the MSc badge intentionally retained in About/Education rather than the hero
- Location and language status: hero and About show `Birmingham, United Kingdom`; English proficiency labels C1 and IELTS 7.5 were removed from both language lines
- About positioning status: headline is now `Data Engineering · Applied ML & Analytics` without a badge row; Calex references are updated to `Data & Analytics Engineer` and the relevant work is highlighted in the paragraph text
- Projects taxonomy status: the projects filter `Machine Learning & AI` is renamed `Data Engineering, ML & AI` (7 cards); IoT EV Fault Detection intentionally stays in `Engineering & Systems` (electrical engineering focus). Counts: All 18, Data Engineering/ML/AI 7, Data Analysis 5, BI & Visualisation 3, Engineering & Systems 3
- Calex data-platform status: `Data Engineering for Learner Analytics & Machine Learning` now leads the project grid, backed by `project-details/learner-analytics-data-engineering.md`, embedded popup content, and `assets/images/projects/learner-analytics-data-engineering.svg`. Its public copy is deliberately generalised under the rules below, uses the project's actual Bronze/Silver/Ops/Gold vocabulary, and describes delivered historical migration plus incremental Bronze/Silver work only; planned Gold, ML, and Power BI score delivery are not claimed as implemented
- Calex experience status: role title is `Data & Analytics Engineer`; the descriptor pill was removed and its content now leads the `.exp-tech` skill tags (`Databricks`, `Power BI`, `ML`) with duplicate tags removed and the broader `Azure Data Engineering` tag omitted as repetitive; bullets lead with Azure Databricks/ADF engineering, then a concise delivered Databricks/Delta Lake Bronze/Silver learner-history pipeline item, then the related ML item (learner stall-risk), followed by GCP and BI delivery
- About Calex highlights: the Calex paragraph uses text-only bold highlights for Databricks, Azure Data Factory, GCP and Azure, applied machine learning models, and Power BI/Qlik reporting
- Contact email status: visible address and both `mailto:` links use `work.adnanm@gmail.com`
- Plan note merged: `C:\Users\adnan\.opencode\plan\portfolio-data-engineering-upgrade.md` decisions are now reflected here
- Resume status: `resume.pdf` exists in project root and is linked in the site
- Photo status: `assets/images/photo.jpg` exists and is linked in the site
- Certificates status: local certificate files exist in `assets/certificates/`
- Certificates UI status: the certificates section now supports category filters (`BI & Visualisation`, `Data Engineering, ML & AI`, `Data & Tools`, `Recognition`)
- Certificate priority rule: Databricks and other major cloud-platform-related certifications are high-value and must lead their relevant certificate category, ahead of the remaining certificates; preserve the separate curated default `All` view unless explicitly asked to change it
- Recognition nav status: the top navigation now includes a `Recognition` anchor that jumps to the awards/recognition section
- Recognition evidence status: certificate links are now attached inside the recognition cards for the RSS commendation, SRM merit, and SRM appreciation items
- Certificate follow-up reminder: add `Encore Award` and `Reward of Excellence` certificate files to `assets/certificates/` and link them into the recognition section when available
- Project screenshots status: `assets/images/projects/learner-analytics-data-engineering.svg` is the original, sanitised architecture preview for the new data-platform card. The other project preview placeholders still use their intended abbreviation fallback when their image is missing
- Confidential-source rule for the Calex work: `databricks project/` contains private workplace reference documents and confidential notebook exports. The supplied Markdown exports appeared patched to use secret-scope calls in a targeted 2026-12-02 scan, but their handover documents record historical literal-credential exposure in earlier notebooks and uploads; rotation must not be assumed complete. It is excluded in `.gitignore`, must never be committed or deployed, and should preferably live outside the portfolio repository. Public portfolio content must not reproduce exact counts, names, credentials, infrastructure paths, notebook code, real learner records, or proprietary screenshots. Use only independently worded, aggregate descriptions such as `millions of historical learning-status records`, plus newly drawn abstract diagrams. Approximation reduces disclosure risk but is not legal clearance; user review and applicable employment/NDA obligations still apply. Do not upload the private source folder or notebook exports to GitHub, including a private repository. A repository can contain only independently authored, sanitised artefacts after the user has approved that scope
- Masarif status: GitHub and live demo links are now present in the project card and spotlight flow
- Project spotlight status: project cards now open a centered single-column popup/modal with inline markdown content, external links, and internal popup scrolling
- Project deep-link status: project popups now sync with `#project-*` URL hashes, auto-open when a matching project hash is visited, and expose a copy-link action inside the popup
- Resume-linking status: the popup deep-link flow is suitable for CV/resume project references, so employers can open a project-specific URL and land directly on that project's detail popup without navigating manually through the site
- Note-loading status: popup notes now have an embedded-content fallback via `assets/js/project-note-content.js`, so they do not rely only on browser markdown file loading
- Note quality status: current project-note content has been strengthened against the master resume, GitHub repos, and local source documents so the popup text reflects stronger outcomes, methods, and standout details

## Latest Confirmed Changes Before This File

- `2026-04-20 13:31:38`: `index.html` updated with the project spotlight/details section and current project-card structure
- `2026-04-20 13:32:13`: `assets/css/style.css` updated with styling for the project spotlight and related UI
- `2026-04-20 13:33:26`: `project-details/*.md` GitHub-backed project note files were added/updated
- `2026-04-20 13:34:50`: `assets/js/main.js` updated to power the project spotlight, `Open Details` buttons, and markdown-note linking
- `2026-04-20`: `index.html`, `assets/css/style.css`, and `assets/js/main.js` updated so project cards open the spotlight directly, show inline markdown note content, and surface live-app links such as Masarif
- `2026-04-22 09:56:26`: `index.html`, `assets/css/style.css`, and `assets/js/main.js` updated so the certificates section supports category filters, includes the newly added certificate assets, and keeps the certificate show-more behaviour in sync with filtering
- `2026-04-22`: certificate verification URLs were audited live; broken Stanford and LinkedIn verify links were replaced with local PDFs, and `Claude 101` was switched to a working Skilljar verification URL
- `2026-04-22`: certificate filter priority was reordered to lead with `Recognition`, and certificate display order was updated to rank recognition first, then ML/AI, then BI, then tools
- `2026-04-22`: certificate filters were adjusted again so `All` is first and selected by default; the collapsed default `All` view now highlights three curated certificates, while expanded `All` still follows the full agreed value ranking
- `2026-04-22`: favicon branding was updated to match the nav logo style with `A.` on a white background, and `CLAUDE.md` was refreshed with the latest certificate and favicon handoff context for future Claude Code sessions
- `2026-04-22`: social/share metadata was corrected so `og:image` and related tags use absolute GitHub Pages URLs instead of relative paths, which should unblock WhatsApp and similar link previews from finding the preview image
- `2026-04-22`: a dedicated social preview image `assets/images/og-preview.png` was generated from the `A.` branding and wired into the Open Graph/Twitter image metadata to replace the headshot as the shared link thumbnail

## GitHub Coverage Check For Portfolio Projects

Projects listed in the portfolio that currently do **not** have a GitHub link in `index.html`:

- Image Caption Generation
- Image Classification with Convolutional Neural Networks
- Mushroom Classification: Edible or Poisonous
- IoT EV Fault Detection & Battery Monitoring
- Workplace Reasoning Knowledge Base in Prolog
- Olympic Medal Prediction With Statistical Learning (card added 2026-06-22)
- Brexit Vote Analysis With Logistic Regression (card added 2026-06-22)

Projects listed in the portfolio that still **do not have matching local note coverage from the currently available source docs**:
- None at the moment

Projects already covered by local GitHub-derived markdown notes:

- Task Tracker App
- ML for Solubility Prediction of Chemical Compounds
- MLP Classification with PyTorch (MNIST)
- Mobile Phone Price-Range Prediction
- Analysis of NHS Dental Statistics
- Statistical Analysis of "Age at First Kill" of Serial Killers
- Effects of Gender Distribution on School Performance
- Hotel Revenue & Customer Analysis
- Walmart Sales & Customer Analysis
- Masarif - Personal Expense Tracker
- Image Caption Generation
- Image Classification with Convolutional Neural Networks
- Mushroom Classification: Edible or Poisonous
- IoT EV Fault Detection & Battery Monitoring
- Workplace Reasoning Knowledge Base in Prolog

Additional local source-note files created from documents currently present in `Resumes & Certs/Project with no GitHub links/`, but **not mapped to current portfolio cards**:

- None at the moment — Olympic Medal Prediction and Brexit Vote Analysis were promoted to project cards on 2026-06-22 (commit `a9f05cb`), with spotlight entries in `main.js` and embedded notes in `project-note-content.js`

## Source-Mapping Notes

- `CW 2 AI - David Hogg.html` maps cleanly to `Image Caption Generation`
- `CW 1 AI - David Hogg.html` maps cleanly to `Image Classification with Convolutional Neural Networks`
- `CW 1 Statistical Learning - Seppo.pdf` maps cleanly to `Mushroom Classification: Edible or Poisonous`
- `IOT BASED REALTIME FAULT DETECTION AND TRANSMISSION OF ELECTRIC VEHICLE.pdf` maps cleanly to `IoT EV Fault Detection & Battery Monitoring`
- `KRR - Brandon Benette.pdf` maps cleanly to `Workplace Reasoning Knowledge Base in Prolog`
- `CW 2 Statistical Learning - Seppo.pdf` is an Olympic medal prediction assignment brief; it now maps to the `Olympic Medal Prediction With Statistical Learning` project card (added 2026-06-22)
- `CW 3 Statistical Learning - Seppo.pdf` is a Brexit logistic-regression assignment brief; it now maps to the `Brexit Vote Analysis With Logistic Regression` project card (added 2026-06-22)
- All current no-GitHub project cards now have matching local source documents and markdown notes

## Requested Next Steps

- Replace the current inline project-details panel with a real popup/modal that opens from clicking a project card
- Keep the full markdown content inside that popup so visitors can read it without leaving the site
- Make the popup itself scrollable so long markdown notes can be read all the way through
- Keep GitHub and live-app links visible inside the popup wherever they exist, while also preserving links on the cards themselves
- Leave the popup structure flexible so images and richer note content can be added later through code updates

Chunked implementation plan:

- Chunk 1: update `ProjectTrack.md` and lock the requirement to a popup-modal direction
- Chunk 2: convert the current `project-spotlight` markup and CSS into a centered popup with backdrop
- Chunk 3: update `assets/js/main.js` so clicking a card opens and closes the popup correctly
- Chunk 4: keep markdown rendering and external links working inside the popup
- Chunk 5: verify the updated JavaScript and modal hooks

## Latest Change Log

### 2026-12-02

- Deployed the user-approved release by pushing `main`: feature commit `a7c0ee6` and final neutral-URL correction `677decc`. GitHub Pages workflow `46933782183` completed successfully for `677decc`; public HTTP and browser checks then passed for the new project, popup, diagram, and experience bullets
- Removed `Calex` from every public project slug and asset URL at the user's request. The public deep link is now `#project-learner-analytics-data-engineering`; its note is `project-details/learner-analytics-data-engineering.md`, and its architecture asset is `assets/images/projects/learner-analytics-data-engineering.svg`. The original Calex-prefixed public slug is retired
- Aligned the Calex experience bullets at the user's direction: the learner-history pipeline bullet now ends with `support training analytics and ML`, and the existing learner stall-risk machine-learning bullet immediately follows it before the GCP item
- Added one concise Calex experience bullet for the delivered Databricks/Delta Lake Bronze/Silver learner-history pipelines: millions of records, incremental API ingestion, conditional merges, and validation supporting training analytics and future ML. Older broader Azure and Databricks bullets did not specifically name this implementation
- Renamed the first project to **Data Engineering for Learner Analytics & Machine Learning** across the card, popup note, architecture diagram, and current project documentation. The title change did not alter the project scope; the case study still explicitly distinguishes future ML from delivered engineering
- Reworked the Calex data-platform card, popup summary/highlights, and full case study to use the project's actual **Bronze, Silver, Ops, and Gold** vocabulary. The business case now leads into the initial Silver copy, repeatable Bronze seed/rebuild, incremental API-to-Bronze ingestion, conditional Bronze-to-Silver merges, and clearly separated future Gold scope
- Recreated `assets/images/projects/learner-analytics-data-engineering.svg` as an original Databricks-specific architecture diagram: generic learning API and historical SQL sources, Spark/Python/PySpark/SQL notebooks, Bronze/Silver/Ops Delta Lake tables, Unity Catalog, secret-backed connections, and Delta recovery. It explicitly marks Gold analytics, model training, and scoring as future, not delivered
- Checked the local popup: the card and diagram load, all 11 rewritten sections and four tables render, embedded content exactly matches its Markdown source, obsolete public `raw`/`curated` layer labels were removed, and JavaScript syntax checks pass
- Reviewed all 11 confidential source Markdown files (5,110 lines) at the user's request without publishing their values. Identified employer-confidential business information, production infrastructure identifiers, personal-data schemas, two account/email identifiers, operational metrics, proprietary implementation logic, and historical credential exposure documented in the handover. A targeted scan found no literal secret values in the supplied patched exports; rotation remains unresolved in the documents
- Expanded the data-platform case study in `project-details/learner-analytics-data-engineering.md` and the embedded popup content: added the business case, initial migration rationale, Bronze/Silver-layer behaviour tables, distinct source watermark versus Silver bookmark controls, and a table explaining the final delivered outputs
- Clarified in the popup that the final delivery is queryable Delta datasets, operational metadata, and controlled notebooks—not a new Power BI interface or live scoring application. Gold model datasets, MLflow promotion, and score delivery remain explicitly future work
- Re-verified locally that the expanded Markdown exactly matches its embedded copy, the popup renders all 11 sections and three explanatory tables, the diagram link works, and the JavaScript parses

- Added `Data Engineering for Learner Analytics & Machine Learning` as the first project card, increasing counts to All 18 and Data Engineering, ML & AI 7; the next visible projects remain Solubility and Serial Killers
- Created `project-details/learner-analytics-data-engineering.md`, the matching `PROJECT_DETAILS` entry, and an embedded popup copy in `assets/js/project-note-content.js`
- Added original abstract architecture art at `assets/images/projects/learner-analytics-data-engineering.svg`; it scales to the browser viewport and contains only generic component labels
- Excluded the confidential `databricks project/` source folder in `.gitignore`; no confidential source documents were added to the site or Git index
- The new public write-up follows a conservative disclosure policy: generic system/organisation descriptions, approximate scale only, no exact operational counts, no names/IDs/credentials/infrastructure identifiers, no notebook code or proprietary screenshots, and no claim that planned Gold/ML/Power BI scoring components are deployed
- Deferred the stall-risk model project because the supplied documents show design/planned phases rather than model implementation/evaluation evidence; the existing broad Calex ML experience bullet remains pending separate source confirmation
- Verified locally in the in-app browser: 18 cards and 7 in the ML filter, expected three-card default, expanded filter counts, embedded full note, loaded SVG preview, direct `#project-learner-analytics-data-engineering` auto-open, diagram HTTP 200, no horizontal diagram overflow, and no console errors

- Removed `Glue` from the hero Data Engineering badge, now `Databricks · ADF · BigQuery`; retained it in the LatentView skills and experience where it reflects actual AWS work
- Tightened the hero stats columns to fit their content on larger screens, removing the excessive empty space between them; retained balanced two-column wrapping on small screens
- Compacted the hero stats block, reduced its vertical spacing, and left-aligned every stat with the rest of the hero content
- Updated the hero bio opening to `building cloud data solutions and pipelines`
- Removed the `Contract title: Data & Systems Analyst` qualifier from the Calex experience card and deleted its unused CSS
- Removed the redundant About badge row (`Databricks`, `Azure Data Factory`, `Power BI`, `Python`) and its unused CSS; the Calex work remains highlighted directly in the paragraph text
- Removed the standalone `Azure Data Engineering` skill tag from the Calex experience card as repetitive; `Databricks` is now the first skill tag
- Changed the contact email and both `mailto:` links to `work.adnanm@gmail.com`
- Added text-only bold highlighting to the About paragraph for the user's Calex work: Databricks, Azure Data Factory, GCP/Azure, applied ML models, and Power BI/Qlik reporting
- Removed the Calex glowing descriptor pill and its CSS/animation; moved `Azure Data Engineering`, `Databricks`, `Power BI`, and `ML` to the beginning of the experience skill tags and removed duplicates
- Verified locally that the descriptor markup/CSS is gone, all 11 Calex tags are unique, the About highlights render, and both email links use the new address
- Aligned the hero, `<title>`, and Open Graph/Twitter titles to `Data Engineering · Applied ML & Analytics`; rewrote the hero bio and meta descriptions around data engineering and applied ML
- Updated experience wording from 5+ to 6+ years across the hero, About, and metadata (3 years 8 months + 2 years 4 months = 6 years)
- Changed location in hero and About to `Birmingham, United Kingdom`; removed `C1` and `IELTS 7.5` from the language lines
- Rebuilt the hero stats as a responsive 2×2 grid with a dedicated `Data Engineering` badge (`Databricks · ADF · Glue · BigQuery`); removed the MSc badge from the hero only, retaining it in About/Education
- Verified the hero in both themes locally with no console errors; metadata, location, languages, stats, and year counts were checked in the DOM
- Repositioned the portfolio toward data engineering: About headline changed to `Data Engineering · Applied ML & Analytics` with Databricks / Azure Data Factory / Power BI / Python badges, and the intro copy now leads with data engineering
- Renamed the Selected Projects filter `Machine Learning & AI` to `Data Engineering, ML & AI`; IoT EV Fault Detection deliberately remains in Engineering & Systems
- Updated the Calex UK experience card to `Data & Analytics Engineer`, added a glowing descriptor pill (`Azure Data Engineering · Databricks · Power BI · ML`) with a gentle glow-pulse animation and reduced-motion fallback, kept the contract title as a qualifier, and rewrote bullets to lead with Azure Databricks/ADF engineering, then ML stall-risk modelling, then BI delivery
- Merged the plan-mode note (`portfolio-data-engineering-upgrade.md`) into this tracker; the two Calex projects remain parked below until details arrive
- Added the `Databricks Fundamentals Accreditation` certificate to the certifications grid under `Data Engineering, ML & AI`, issued by Databricks and dated December 2026
- Linked the new card to `assets/certificates/2308_3_1882983_1796212044_Databricks - Generic.pdf` and ranked it first in the Data Engineering/ML/AI group, ahead of `Data Scientist with Python Track`
- Renamed the certificates-only `Machine Learning & AI` filter to `Data Engineering, ML & AI`; the separate project filters remain unchanged
- Added a durable certificate-ordering rule to this file and an implementation note beside `certOrderRank`: Databricks and major cloud-platform-related certifications lead their relevant category before the remaining certificates
- Verified locally that Databricks is first in both the collapsed and expanded Data Engineering, ML & AI views, while the curated default `All` view remains unchanged
- Verified locally that the certificate totals now show 19 overall, 7 under Data Engineering, ML & AI, and 4 under Data & Tools; the expanded filter includes the new card, and the linked PDF returns 200 with valid PDF content
- A live-site audit earlier in this session confirmed all then-linked certificates worked; remaining coverage gaps are `LatentView Data Services Foundation`, `Reward of Excellence`, and `Encore Award`
- The same audit found that the public Task Tracker GitHub link returns 404 and that all 17 project screenshot placeholders return 404 before their intended fallback behaviour
- Tracker maintenance: corrected the `GitHub Coverage Check` and `Source-Mapping Notes` sections, which still listed Olympic Medal Prediction and Brexit Vote Analysis as unmapped source notes even though both became project cards on 2026-06-22 (commit `a9f05cb`)

### 2026-06-22

- Removed the "Open to Opportunities" hero label badge from the top of the hero section
- Deleted the HTML div (`.hero-label` + `.hero-label-dot` span) from `index.html`
- Removed the associated CSS rules (`.hero-label`, `.hero-label-dot`, `@keyframes pulse`) from `assets/css/style.css`
- Committed and pushed to `origin/main`

### 2026-05-07

- Added hover-to-flip profile picture in the hero section
- By default the circle shows "AM." initials — Plus Jakarta Sans weight 800, white text, green period matching the nav-logo style
- Hovering on desktop (CSS `@media (hover: hover)`) flips the card 180° to reveal `assets/images/photo.jpg`
- Tapping on mobile toggles a `.flipped` class (JS checks `matchMedia('(hover: hover)')` to avoid double-firing on desktop)
- Keyboard users can also flip with Enter or Space
- Implementation: `.photo-front` / `.photo-back` faces inside `.hero-photo` with `transform-style: preserve-3d`, `backface-visibility: hidden`, and a `rotateY(180deg)` transition
- Old `onload`/`onerror` inline handlers and `.photo-initials` fallback removed; replaced by the structured flip card markup

### 2026-05-04

- Replaced emoji contact icons with glowing frame SVG icons in the Contact section
- All three icons use a consistent 62×62px rounded frame (border + layered box-shadow glow) that intensifies on card hover
- Email: green glowing frame (`var(--accent)` / `#16a34a`) with an outline envelope SVG
- LinkedIn: LinkedIn blue glowing frame (`#0077B5`) with an outline `in` mark SVG
- GitHub: silver-white glowing frame (`#c9d1d9`) with an outline octocat SVG
- CSS: `.contact-icon` converted from `font-size: 2rem` to a sized flex container; per-icon colour, border, and glow rules added in `style.css`
- About Me location changed from `Daventry, United Kingdom` to `Coventry, United Kingdom`
- Project card banner height reduced from `160px` to `90px` for a slimmer ribbon
- Education degree label corrected to `BTech Electrical & Electronics Engineering` (reverted a brief `BEng/BTech` experiment)

### 2026-04-27

- Added dark mode with a toggle button in the top navigation (sun/moon icon)
- Dark mode is the default; user preference is persisted in `localStorage`
- A flash-prevention inline script in `<head>` sets `data-theme` on `<html>` before CSS loads
- CSS uses `[data-theme="dark"]` variable overrides: dark background (`#0d1117`), card (`#1a2233`), text (`#e2e8f0`), muted (`#8b9ab5`), lightened accent variants for readability, dark border (`#1e2d3d`)
- Specific overrides cover header background, project spotlight modal (shell, header, close button, desc, sections, note content text/code/blockquote/table), and education badges
- Theme toggle button lives in a new `.nav-end` flex wrapper alongside the existing Contact CTA
- Mobile nav uses CSS `order` to keep logo+toggle on row 1 and links on row 2 (flex-wrap)
- Light mode is unchanged; toggling shows sun icon (in dark) or moon icon (in light)

### 2026-04-26

- Added a `Recognition` nav item in `index.html` that links the top bar directly to the `#awards` section
- Kept the section anchor as `#awards` so existing scrollspy and section behaviour continue to work without JavaScript changes
- Attached `View Certificate` links inside the recognition cards for `Certificate of Commendation`, `Certificate of Merit — Best Project`, and `Certificate of Appreciation`
- Left `Reward of Excellence` and `Encore Award` without links because matching certificate files are not yet present in `assets/certificates/`

### 2026-04-25

- Added `Task Tracker App` as the 15th project card (`data-project="task-tracker"`, `data-category="engineering"`)
- GitHub link: `https://github.com/AdnanMalik0/task-tracker-app` — no public live URL (app is behind Cloudflare Access auth)
- Created `project-details/task-tracker.md` with a full portfolio-style note
- Added `"task-tracker"` entry to `PROJECT_DETAILS` in `assets/js/main.js`
- Added embedded note content to `assets/js/project-note-content.js`
- Updated filter counts in `index.html`: All 14 → 15, Engineering & Systems 2 → 3
- Card placed as "Engineering 3" after the Prolog KB card in the HTML

### 2026-04-22

- Added certificate category filters to the portfolio using the same taxonomy already used elsewhere in the site (`BI & Visualisation`, `Machine Learning & AI`, `Data & Tools`, `Recognition`)
- Added the newly supplied Microsoft Learn, Power BI, Claude, and AI-for-Work certificate files into the certificates section
- Updated the certificate JavaScript so filter counts and the "Show all certificates" control work together correctly
- Recorded the follow-up reminder that `Encore Award` and `Innovator Award` certificate files still need to be added and linked later
- Verified live certificate URLs on 2026-04-22: `verify.skilljar.com` for `Claude 101` returned `200 OK`; the two LinkedIn Learning certificate URLs returned `404 Not Found`; the Stanford verification hostname did not resolve from the check environment, so those broken verify links were replaced with local PDFs
- Reordered the certificate experience to prioritise `Recognition` in filters and rank certificates by portfolio value rather than by file-add order
- Updated the default certificate landing state so visitors first see a curated top-three (`Certificate of Commendation`, `Data Scientist with Python Track`, `Applied Machine Learning: Foundations`) before expanding the full ranked list
- Updated the site favicon to an `A.` mark derived from the top-left `Adnan.` branding, and added `assets/images/favicon-review.svg` as the standalone review/source SVG for future favicon iterations
- Updated `index.html` share metadata to include canonical URL, absolute `og:url`, absolute `og:image`, image dimensions/type/alt, and `twitter:image` so social scrapers are not relying on relative asset paths
- Replaced the social preview source image with a dedicated branded card (`assets/images/og-preview.png`) so WhatsApp and similar apps are not relying on the headshot for link thumbnails

### 2026-04-20

- Created `ProjectTrack.md` as the persistent project handoff log for future AI sessions
- Recorded the current portfolio status based on the live workspace
- Recorded which listed portfolio projects do not currently have GitHub links
- Recorded the original gap that `Masarif` had a GitHub link but no local markdown note at the time this tracker was first created
- Added `project-details/masarif.md` as a local copy of the current GitHub `README.md`
- Added local project-detail notes for `Image Caption Generation`, `IoT EV Fault Detection & Battery Monitoring`, and `Workplace Reasoning Knowledge Base in Prolog`
- Added source-summary notes for `Olympic Medal Prediction With Statistical Learning` and `Brexit Vote Analysis With Logistic Regression` because those documents are present in the source folder even though they do not match current portfolio card titles
- Re-checked the source folder after new files were added
- Added `project-details/cnn-image-classification.md` from `CW 1 AI - David Hogg.html`
- Added `project-details/mushroom-classification.md` from `CW 1 Statistical Learning - Seppo.pdf`
- Updated `project-details/README.md` to reflect the expanded note coverage
- Updated this file to record that all current no-GitHub portfolio cards now have matching local notes
- Extended `assets/js/main.js` so all 14 current portfolio cards now have spotlight metadata and note-file mapping
- Updated the spotlight to fetch and render project markdown notes inline instead of only linking out to the `.md` files
- Enabled card-level click and keyboard opening for the project spotlight
- Enabled the Masarif live demo link in the card and spotlight link flow
- Recorded the next requested UI direction: replace the current inline spotlight with a popup/modal reader for project markdown content
- Converted the project-details UI from an inline panel into a centered popup/modal with backdrop
- Removed the auto-open behaviour so project details only appear when a visitor clicks a card
- Kept markdown notes loading inline inside the popup and kept GitHub/live-app links visible inside it
- Added `assets/js/project-note-content.js` as an embedded copy of the project note files for popup fallback rendering
- Simplified the popup to a cleaner single-column reading layout with no left-side screenshot area
- Updated `assets/js/main.js` to prefer embedded note content first, with direct markdown-file loading only as a fallback path
- Rewrote `project-details/masarif.md` into the same portfolio-note style used for the other projects
- Removed the separate markdown-file link from the popup because the note content is already rendered inside it
- Standardised project-facing wording so `GitHub Repository` is used instead of plain `repository`
- Hardened the popup for long-note reading by restoring focus to the clicked card on close, trapping keyboard focus inside the modal, and resetting modal scroll to the top on open
- Added small scrollbar and scrolling refinements to make long project notes feel cleaner inside the popup
- Added GitHub Pages deployment support files: `.nojekyll`, `404.html`, and `README.md`
- Prepared the project for GitHub Pages publishing as a static site from the `main` branch root
- Initialised Git locally in this folder with the `main` branch so it is ready to connect to a GitHub remote
- Extracted and reviewed the master resume source `Resumes & Certs/Adnan Malik Resume GCC - Master.docx` to capture project details that were stronger than the older markdown notes
- Re-read current portfolio projects against all available sources: GitHub repos where applicable, the master resume, and local PDF/HTML source documents for non-GitHub projects
- Rewrote the current `project-details/*.md` notes so each project popup better highlights scope, methods, outcomes, and standout portfolio value
- Explicitly corrected the solubility project note to include the consensus-of-crowd / top-performing-models consensus approach that had previously been missing from the popup content
- Strengthened the mobile price-range note to include the repo's statistical-testing angle, especially ANOVA, so the popup reflects both exploration and validation
- Rebuilt `assets/js/project-note-content.js` from the latest markdown files so the popup reader now serves the updated stronger note content
- Reworked popup wording so employer-facing evidence is shown instead of repo-style or local file-inventory language
- Renamed the popup section label from `Project Assets` to `Evidence Included`
- Renamed the popup note section label from `Portfolio Note` to `Project Overview`
- Removed internal local-path phrasing from the non-GitHub project notes where that wording was not useful to a portfolio viewer
- Connected the local repository to `https://github.com/AdnanMalik0/portfolio`
- Created the first local Git commit: `Initial portfolio site`
- Removed the GitHub Actions Pages workflow after GitHub rejected workflow-file push permissions for this account context
- Switched the deployment plan to standard GitHub Pages branch publishing from `main` root, which is sufficient for this static site
- Pushed the `main` branch successfully to GitHub

## Deployment Status

- **Live URL**: `https://adnanmalik0.github.io/portfolio`
- **Deployment method**: GitHub Pages branch publishing from `main` root
- **Last confirmed live check**: 2026-12-02 — final release commit `677decc` deployed successfully through GitHub Pages workflow `46933782183`; verified live project title, 18-card total, full popup/business case, updated Calex experience bullets, neutral project deep link, diagram HTTP 200/SVG content type, and absence of the retired Calex-prefixed public slug
- **Current local preview**: 2026-12-02 — http://127.0.0.1:8000/ (or open `index.html`); contains the new data-platform card, 18 projects, passing popup/deep-link/filter checks, and the sanitised architecture SVG

## Next Likely Work Items

- Reconcile the existing Calex experience bullet stating `Developed machine learning models ... predict ... learners stalling` with actual implementation evidence. The supplied MLOps documents describe model design and roadmap, not trained/evaluated models or automated score delivery; do not use them as evidence for the current bullet without separate confirmation
- Add `Learner Stall-risk Prediction Model — Calex UK` only when implementation/evaluation evidence is available, or explicitly label it design-stage if the user requests a design project. The current evidence supports target/label definitions, planned feature engineering, MLflow champion/challenger design, and future weekly scoring, but no model-performance results or production outcome
- `Data Engineering for Learner Analytics & Machine Learning` was added 2026-12-02 as the implemented portion of the previously planned medallion project; do not expand its scope beyond the supplied delivery evidence without new source material
- Add `Reward of Excellence` and `Encore Award` certificate files and attach them in the recognition section
- Add project screenshots to `assets/images/projects/`
- Test the popup/modal reading flow in a browser, especially the longer `project-details/masarif.md` note and mobile scrolling
- Add manual images only to selected projects later if needed, now that the popup layout is intentionally text-first

## Recent Changes — 2026-04-20 (latest+)

- **Tracker sync deployment**: Committed and pushed the current `ProjectTrack.md` updates so GitHub now reflects the confirmed SSH remote, popup deep-linking, and resume-ready project-link behaviour recorded in this session

## Recent Changes — 2026-04-20 (latest+)

- **Resume-ready popup links**: Confirmed the `#project-*` deep-link behaviour matches the intended CV/resume use case, so project mentions can point straight to the relevant popup content on load

## Recent Changes — 2026-04-20 (latest+)

- **Git remote baseline**: Confirmed the repository `origin` is using the SSH remote `git@github.com:AdnanMalik0/portfolio.git`; tracker wording updated to match the actual repo config

## Recent Changes — 2026-04-20 (latest+)

- **Project popup deep-linking**: Opening a project popup now updates the URL to a shareable `#project-*` hash, visiting a matching hash auto-opens that project, and the popup header now includes a `Copy link` action for direct sharing

## Recent Changes — 2026-04-20 (latest+)

- **Experience accordion**: Both exp cards now collapsed by default showing only role, period, and company. Clicking expands to reveal tech tags, bullet points, and KPI pills. Chevron rotates on expand/collapse.

## Recent Changes — 2026-04-20 (latest)

- **Hero stat alignment**: Each stat block now uses flex-column + align-items center so "5+", badges, and labels are all centre-aligned consistently across all four stats on desktop and mobile
- **Certs default**: Reduced from 6 to 3 shown before "Show all" button
- **Awards default**: Reduced from 4 to 2 shown before "Show all" button

## Recent Changes — 2026-04-20 (theme & content)

- **Hero background**: Darkened further to near-black deep green #021a0c
- **Location removed**: Removed all mentions of UAE, Saudi Arabia, Qatar, GCC, and "Open to relocation" location lists — kept generic
- **Show more/less toggle**: Single button toggles between "Show all X" and "Show less" for Projects, Certs, Awards; "Show less" scrolls back to section top
- **Projects heading**: "Selected Projects"
- **Projects description**: Simplified one-liner
- **About role title**: "BI & Data Analyst · ML Practitioner & Engineer"
- **Project card order**: First 3 shown are Solubility → Serial Killers (R) → Masarif

## Recent Changes — 2026-04-20 (theme)

- **Colour theme**: Changed from cyan/blue to dark green. Accent is now green-600 (#16a34a), dark #15803d, darker #166534, light tint #f0fdf4. Gradient goes green-600 → emerald-600. All rgba shadow/glow values updated to match.

## Recent Changes — 2026-04-20 (latest++)

- **Show more/less toggle**: Single button now toggles between "Show all X" and "Show less" for Projects, Certificates, and Awards. Clicking "Show less" collapses and scrolls back to the section.
- **Projects heading**: "Selected Projects"
- **Projects description**: Simplified — "Explore some of my projects below — spanning machine learning research, statistical analysis, BI dashboards, and engineering systems."

## Recent Changes — 2026-04-20 (latest+)

- **Show less toggle**: All three collapsible sections (Projects, Certificates, Awards) now show a "Show less" button at the top of the list after expanding, and the "Show all" button at the bottom disappears. Clicking "Show less" collapses back and scrolls to the section top.

## Recent Changes — 2026-04-20 (latest+)

- **Project card order**: First 3 cards (default visible) are now: ML Solubility → Serial Killers Age Analysis (R) → Masarif

## Recent Changes — 2026-04-20 (latest)

- **About section title**: Changed to "BI & Data Analyst · ML Practitioner & Engineer"
- **Projects heading**: Updated to "A Glimpse of My Work" with copy that communicates these are a curated selection from a broader body of work
- **Projects initial cards**: Reduced from 6 to 3 cards shown before "Show all" button

## Recent Changes — 2026-04-20 (continued)

- **Mobile nav overhaul**: Removed hamburger/dropdown entirely on mobile. Nav links now display as a horizontally scrollable always-visible pill row below the logo — no tap required to reveal navigation
- **Show more on all screens**: Removed mobile-only gate; Projects (>6), Certificates (>6), Awards (>4) now collapse and show a "Show all" button on both desktop and mobile
- **Projects section heading**: Updated to "Explore My Projects" with more inviting copy that prompts visitors to click cards

## Recent Changes — 2026-04-20 (this session)

- **Mobile section collapse**: Projects (>4), Certificates (>4), Awards (>3) now collapse on mobile (≤768px) with a "Show more" button — prevents excessively long scroll on phone
- **Sticky nav on mobile**: Removed the `header { position: relative }` override that was disabling sticky behaviour on mobile; header now stays pinned at top on all screen sizes
- **Scrollspy**: Added `IntersectionObserver`-based scrollspy that highlights the active nav link as the user scrolls through each section (works on both desktop and mobile)

