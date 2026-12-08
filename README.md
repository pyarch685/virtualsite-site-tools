# VirtualSite Site Tools

**Survey to Revit site model in minutes, driven from your AI assistant.**

VirtualSite Site Tools is a Revit tool pack for architectural practices. Ask your AI assistant (Claude Desktop or Cursor) to build a site model, and the tools take the surveyor's files and produce a working Revit site model:

- toposurface from the surveyor's XYZ point file
- benchmark at the internal origin, with shared coordinates matched to the survey
- survey DWG linked by shared coordinates
- levels set to the design floor levels, one per building
- building pads from the DWG outlines, at the design level or a set height above natural ground

Making these models by hand is heavy lifting. The tools do that part, so the architect keeps the design.

> Built by Malama Mumba, PrArch (SACAP): a registered professional architect with 25+ years of built-environment experience in government and the private sector, on large construction projects. Trained and experienced in project management using the JBCC and NEC contracts.

---

## How it works

```
Survey XYZ + DWG ──► AI assistant ──► MCP server ──► pyRevit extension ──► Revit site model
                     (picks tools     (validated     (runs inside        (topo, coordinates,
                      and values)      inputs)        your Revit)          levels, pads)
```

- **The AI assistant decides which tool to run and with what inputs. It never calculates a value itself.** Every number (point clean-up, coordinate transforms, pad heights above natural ground) is computed by tested Python code.
- **Your template, not ours.** A one-off `configure_practice` step reads your practice's Revit template. Level names, view names and wall, floor and pad types all come from that template.
- **Runs on your machine.** The models stay in your Revit, on your machine.

## Proven on live projects

The tools were first built for, and tested on, the architect's own live projects:

| Project | Survey | Output |
| --- | --- | --- |
| Rural primary school, Limpopo | 5,916 survey points, DWG with 10 building outlines | Toposurface, shared coordinates, 3 classroom-block levels, 10 building pads |
| Secondary school, Eastern Cape | Contour DWG, 2,593 points after de-duplication | Toposurface across a 13 m height range, 15 linked building models |

<!-- Screenshots: add images to docs/ and uncomment
![Toposurface and building pads](docs/topo-pads.png)
![Site plan with linked survey](docs/site-plan.png)
-->

## Tools in v1

| Tool | What it does |
| --- | --- |
| `configure_practice` | One-off setup: reads your template and saves your practice's settings |
| `inspect_survey` | Reports point count, elevation range, coordinate order and likely benchmarks; changes nothing |
| `create_site_model` | Starts a site-only model from your template in the project folder |
| `build_terrain` | Builds the terrain from survey points, or from contour layers when there is no point file |
| `set_survey_coordinates` | Places the benchmark at the internal origin and sets shared coordinates to the survey |
| `link_survey_dwg` | Links the survey DWG by shared coordinates and raises it above the terrain |
| `set_ground_floor_level` | Sets ground floor to the design level; the other levels move with it |
| `create_building_pads` | Pads from DWG outlines, at a given level or a set offset above natural ground |
| `prepare_site_plan` | Sets up your site plan view; deletes nothing from your template |
| `site_model_report` | Summarises points, benchmark, levels and pads for the architect to check |

Each tool runs in one Revit transaction, works only on the site model, lists what it changed and can be undone.

## Requirements

- Autodesk Revit 2023 or later, with pyRevit
- Claude Desktop or Cursor (ChatGPT support is planned)
- Windows

## Coming in 2027

- Council submission pack (SANS 10400-A drawing graphics, coverage and FAR, checklist)
- SANS 10400 compliance checks
- Stage 1–6 report generation
- Existing-building models from site photographs, site sketches and scanned plans

**Planned:** contract administration tools that help architects and project managers run JBCC and NEC contracts.

## Get it

The tool pack is licensed to practices and includes paid onboarding, in which your template is configured. This repository is a showcase; the source code is private.

**Contact:** Malama Mumba · [malama@virtual-site.co.za](mailto:malama@virtual-site.co.za) · +27 76 704 9969
VirtualSite (Pty) Ltd, Johannesburg, South Africa
