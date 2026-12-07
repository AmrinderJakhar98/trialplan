# TrialPlan

**Free planning software for field trials, in your browser.**
Choose the design, lay it out on your field, then analyze the harvest.

**Open the app:** https://amrinderjakhar-trialplan.share.connect.posit.cloud/

TrialPlan is for agronomy researchers, extension staff, students and growers who run replicated field trials.
It uses free public data only, and nothing needs to be installed.

> This repository holds the documentation, examples and citation for TrialPlan. The source code will be released
> with the paper. See [License](#license).

## Workflow at a glance

| Step | Tab | What you do | What you get |
|---|---|---|---|
| 1. Choose the design | Design Advisor | Enter your factors, levels and, if you have it, a past CV | A design, the number of blocks you need, a randomized field book |
| 1. (check) | Compare designs | Compare two designs on the same field | Which design is more precise there |
| 2. Lay it out | Field Layout | Load or draw the field boundary | Plot map, field book, shapefile, GPX for a phone, crew plot grid |
| 2. Lay it out | On-farm & Rx | Set the planter and header width and an AB line | Strip map and rate files for the controller |
| 2. Lay it out | Irrigation | Set the pivot center and radius, or a lateral line | Sector map, layout and notes on what can be tested |
| 3. Analyze | Analyze my trial | Upload the filled-in field book | Means with letters, a chart, a report, and R and Python code |

Side tools: **Management Zones**, **Field Layers** (elevation, soil, NDVI), **Site Dossier** (weather and soil of
your sites) and **Learn Design** (short lessons and a simulator).

## Start here

- [Walkthrough: a corn hybrid x seeding rate trial, from Home to Analyze](docs/walkthrough.md)
- [Example files](examples/) to try every step without your own data

## Supported inputs

| Input | Formats |
|---|---|
| Field boundary | Zipped shapefile, GeoJSON, KML or KMZ, or draw it on the map |
| Field book (Analyze) | CSV or Excel, one row per plot |
| Sites (Site Dossier) | CSV or Excel, one row per site and season |
| Saved plan | `.json`, made by Save plan in the app |

Uploads are limited to 25 MB.

## Known limits

- One trial per plan. Save the plan file to keep your work: the browser keeps a copy, but not the field.
- Soil, weather and imagery come from free public services (USDA Soil Data Access and SSURGO, NASA POWER, Daymet,
  USGS 3DEP, Microsoft Planetary Computer). If one is down, that step waits or says so; try again later.
  Soil maps cover the United States only.
- Open data are a guide. Walk the field before you commit.
- The app runs on the free plan of Posit Connect Cloud, so the first open can be slow.

## How to cite

Use the **Cite this repository** button on this page, or:

> Amrinder Jakhar (2026). TrialPlan (version 1.1.0): planning software for field trials.
> https://amrinderjakhar-trialplan.share.connect.posit.cloud/

Please also cite the data sources you used; the app's reports and ZIP files name them.
BibTeX and RIS are in the app under **About > How to cite**.

## Questions and bugs

Open an [issue](../../issues) with the tab, what you clicked and the message you saw.

## About

Made by [Amrinder Jakhar](https://amrinderjakhar.com), PhD candidate, Bastos Lab, University of Georgia.

## License

The documentation and example files in this repository are under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The app's source code is not in this repository and is
all rights reserved for now. The files you download from the app (field books, maps, rate files) are yours to use
and share. See [LICENSE.md](LICENSE.md).
