# Marks-Repo

Documents and demo videos about **Vintegra**, a product-lifecycle platform I designed and built. Vintegra keeps
requirements, design decisions, BOMs, work instructions, builds, tests, service, problems and changes on one digital
thread, so a change made in one place is seen everywhere it matters. The code is in a private repository; this one is
for sharing.

My claim is that organizations that have integrated specialized tools, end up with an intermediate step as Engineering builds and refines the core product definition, if each function uses there specialized toolset, have a reconciliation step where they need to true up their understanding of the current product definition within their specialized tool set.

This can be considered sub-function optimization, where each sub function adopts their own toolset, requiring this transfer and truing of data. The result is larger teams, shower go live, more errors, and definition leak as engineers tell their down stream stakeholders that the current version of design is incorrect or about to change. So more time, more labor, more errors. 

If orgs adopt INTEGRAL PLM or MBSE, they reduce time, labor costs and errors.  Recognizing that the adoption may be piece meal over time, the benefits increase as more modules of the integral suite are adopted. Yes, the individual modules may not be best in class, but sufficient. The idea is to be lifecycle optimized and not sub function optimized.

With that tought, the idea is to have a simpler modular system, with less bells and whistles, but holisticallparticularly for small and medium sized OEMs, and accelerate GTM by 20% - 40%.

What you'll find here:

- [Documents](#documents-docs): analyses, the capabilities document, a case study and market research
- [Videos](#videos-videos): a narrated walkthrough of each module

## Documents (`docs/`)

### Analysis: what disconnected BOMs cost a program (`docs/analysis/`)

Interactive pages that model a program's product maturity over time and where the time goes, by function. Each has
sliders to adjust the assumptions. GitHub shows HTML files as source code: download a file and open it in a browser
to see the page.

| Document | What it shows |
|---|---|
| [BOM Reconciliation Lag](docs/analysis/bom-reconciliation-lag.html) (version 1) | Each downstream group (manufacturing planning, logistics planning, procurement) pulls the released E-BOM, translates it and reconciles it into its own tool. The page measures the weeks that effort takes, with no gain in product maturity, against one shared, synchronized BOM. |
| [BOM Lag with Parallel L-BOM](docs/analysis/bom-lag-parallel-lbom.html) (version 2) | The same model, with logistics planning building the L-BOM from the released E-BOM at the same time as manufacturing planning builds the M-BOM. |
| [Co-Developed BOMs](docs/analysis/bom-codeveloped.html) (version 3) | The E-BOM, M-BOM and L-BOM built together on one shared parts list. Manufacturing and logistics planning start once the design is partly mature and follow it as it changes. The model counts the rework that following a moving design costs. |

### Capabilities (`docs/capabilities/`)

| Document | What it is |
|---|---|
| [Vintegra capabilities](docs/capabilities/Vintegra-capabilities.docx) (Word) | What Vintegra does, module by module, with screenshots from a demo program. It covers requirements, trade studies, BOMs, process sheets, builds, tests, service, problem reports and change control, and how they connect. Written in December 2026. |

### Case study (`docs/case-study/`)

| Document | What it is |
|---|---|
| [Building Vintegra: a case study](docs/case-study/Building-Vintegra-case-study.docx) (Word) | How one engineer took Vintegra from an empty repository to a six-module product-lifecycle platform in 22 days. It took 219 merged pull requests, 147 database migrations and nearly 4,000 automated tests, counted on 2 December 2026. The founder set the direction, judged the engineering and merged the work; parallel Claude Code sessions wrote the code, tests and migrations. |

### Research (`docs/research/`)

| Document | What it is |
|---|---|
| PLM Pain Map: [Word](docs/research/PLM-Pain-Map.docx), [PDF](docs/research/PLM-Pain-Map.pdf) | Market research, November 2026. Where customers of PTC Windchill, Siemens Teamcenter and Oracle Agile PLM say it hurts, which of those problems Vintegra already relieves, and where nobody else is filling the gap. |

## Videos (`videos/`)

Narrated walkthroughs of each Vintegra module, recorded in the app with a demo program. Each comes in two formats:
**widescreen** (1920 × 1080) for presentations and **square** (1080 × 1080) for social posts. GitHub opens each file
on its own page; download it to watch.

| Module | What it shows | Length | Widescreen | Square |
|---|---|---|---|---|
| Product overview | From first requirement to the part in service: how the modules connect on one product | 2:28 | [product.mp4](videos/product.mp4) | [product-square.mp4](videos/product-square.mp4) |
| Program review | The whole program on one page | 0:37 | [program-overview.mp4](videos/program-overview.mp4) | [program-overview-square.mp4](videos/program-overview-square.mp4) |
| Requirements | Prove every requirement is met, from stakeholder need to component | 0:55 | [requirements.mp4](videos/requirements.mp4) | [requirements-square.mp4](videos/requirements-square.mp4) |
| Trade studies | Decisions you can defend | 1:01 | [trade-studies.mp4](videos/trade-studies.mp4) | [trade-studies-square.mp4](videos/trade-studies-square.mp4) |
| Risk management | See risks coming | 0:42 | [risks.mp4](videos/risks.mp4) | [risks-square.mp4](videos/risks-square.mp4) |
| iBOM | Five BOMs, one thread | 0:55 | [ibom.mp4](videos/ibom.mp4) | [ibom-square.mp4](videos/ibom-square.mp4) |
| Change control | Every change, on the record | 0:52 | [changes.mp4](videos/changes.mp4) | [changes-square.mp4](videos/changes-square.mp4) |
| Procurement | Tenders you can stand behind | 0:48 | [procurement.mp4](videos/procurement.mp4) | [procurement-square.mp4](videos/procurement-square.mp4) |
| Process sheets | Write each procedure once | 0:41 | [process-sheets.mp4](videos/process-sheets.mp4) | [process-sheets-square.mp4](videos/process-sheets-square.mp4) |
| Build | Every unit, step by step | 0:52 | [build.mp4](videos/build.mp4) | [build-square.mp4](videos/build-square.mp4) |
| Problem reports | From first report to proven fix | 1:01 | [problem-reports.mp4](videos/problem-reports.mp4) | [problem-reports-square.mp4](videos/problem-reports-square.mp4) |

---

© 2026 Mark Routson. All rights reserved. Do not copy, distribute or reuse without written permission.
