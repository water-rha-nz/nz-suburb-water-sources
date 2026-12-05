Explore NZ Suburb Water: source bibliography for New Zealand suburb-level water-demand variables
Version 1.0 (December 2026)

Creator:  Rory Hammond, University of Auckland
Built with: vibecoded using Claude Opus 5.5 (Anthropic)
DOI:      https://doi.org/10.5281/zenodo.24856530 (version 1.0; latest version: https://doi.org/10.5281/zenodo.24856529)
Licence:  CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)

ABOUT
LINZ, Stats NZ and climate data from OpenMeteo compiled in a database for research. The following were also compiled and integrated: residential water charges 2026/27 for each council or water provider; and smart water meter deployment documents.

Vibecoded using Claude Opus 5.5.

This repository has been developed with minimal validation and is more a form of guidance than a source of truth.

Reference with caution.

WHAT THIS IS
A list of the public sources behind the suburb-level variables prepared by
Explore NZ Suburb Water (https://github.com/water-rha-nz/explore-nz-suburb-water).
It covers:
  - land, census and climate data: LINZ layers and aerial imagery, Stats NZ
    2023 Census tables and Statistical Area 2 boundaries, and Open-Meteo
    historical weather with the ERA5 and ERA5-Land reanalyses behind it;
  - residential water charges for 2026/27, one entry per council or water
    service provider;
  - smart water meter deployment documents: council pages, tenders on the
    Government Electronic Tenders Service (GETS), plans, reports and notices.

The record holds the list of sources only. It contains no water consumption
data, and none of the source documents: follow each entry's link to reach them.

FILES
  nz-suburb-water-sources-v1.0.bib   BibTeX (natbib / apalike compatible).
                                     Corporate authors are double-braced.
  nz-suburb-water-sources-v1.0.csv   The same entries as a table (UTF-8 with
                                     BOM, so Excel shows macrons correctly).
  README.txt                         This file.

CSV COLUMNS
  key                      BibTeX citation key (the same in both files)
  section                  Land, census and climate data | Residential water
                           charges 2026/27 | Smart water meter deployments
  author_or_organisation   Person(s) or organisation; "others" = et al.
  title                    Title of the document, page or dataset
  year                     Year of the document ("n.d." = undated)
  published_in             Journal, publisher or service, where given
  url                      Link to the source (a DOI link where one exists)
  note                     Details such as dates, tender type or licence
  accessed                 Date the link was last checked (YYYY-MM-DD)

NOTES
  - Water charge entries are titled "Residential water charges 2026/27"; the
    url column gives the specific document for each provider.
  - Web pages can change after the accessed date. One entry gives an Internet
    Archive copy as well.
  - Each source keeps its own copyright and licence. LINZ, Stats NZ and
    Open-Meteo data are CC BY 4.0. Council documents are subject to each
    council's terms.

HOW TO CITE
  Hammond, R. (2026). Explore NZ Suburb Water: source bibliography for New
  Zealand suburb-level water-demand variables (Version 1.0) [Data set].
  Zenodo. https://doi.org/10.5281/zenodo.24856530
