Date: Dec 1, 2026

Mode: read-only

Model: GPT 6.2 Sol (Medium)

Effort: medium

Input: day02-sources-table-v2.pdf



\## Prompt used

Read-only. Below are my own notes on data sources for Indian crop varieties. 

Organise them into one table: source, owner, fields available, format, terms 

of use, last updated, trust level, usefulness for banana and rice. Use only 

what is in my notes. If something is missing, write UNKNOWN. Do not add 

varieties, numbers or sources from memory.



\## Codex output 

| Source | Owner | Fields available | Format | Terms of use | Last updated | Trust level | Usefulness for banana and rice |

|---|---|---|---|---|---|---|---|

| SeedNet India / SATHI Portal (`seednet.gov.in`, `seedtrace.gov.in`) | Seed Division, Department of Agriculture \& Farmers Welfare, Government of India | Crop and variety names, certification class, lot and tag numbers, packaging, quantity, price, breeder seed indents and allocations, Gazette notifications, release committee minutes, and state or situation-specific variety lists. Login-only grower records include location, plot, area, sowing window, and source seed documents. | Searchable web database, dashboards, and downloadable PDFs. Transactional modules require login. No public REST API. | Users submitting data must accept portal terms. Published Gazette notices and variety lists are public records. The notes report no explicit Creative Commons or OGL label on legacy search pages. | Active seasonal updates, including 2024–25 indents and FY 2025–26 notices. Exact date UNKNOWN. | Very high for statutory notification status. | \*\*Banana and rice:\*\* Verify whether a variety is officially notified under the Seeds Act, 1966. |

| ICAR KRISHI Portal (`krishi.icar.gov.in`) | Indian Council of Agricultural Research (ICAR) | Titles, authors, institutes, publication years, keywords, abstracts, crop identifiers, and coordinates. Also includes coordinated trial data, germplasm characterization, varietal performance records, and experimental, observational, and survey data. | Web repository, PDFs, spreadsheets and tabular datasets, and OGC-compliant geospatial layers. | ICAR Open Access and Research Data Management policies, ICAR Data Licence, and OGL. Attribution required. Raw institute datasets may be restricted pending validation. | Ongoing submissions through 2025–2026. Exact date UNKNOWN. | High for institutional and peer-reviewed research. Preliminary datasets require separate assessment. | \*\*Banana and rice:\*\* Research papers, trial metrics, germplasm characterization, and varietal performance. Crop-specific coverage UNKNOWN. |

| Open Government Data Platform India (`data.gov.in`) | National Informatics Centre (NIC) | Market records include state, district, market, commodity, variety trade name, grade, arrival date, and minimum, maximum, and modal prices. Production records include state or UT, district, crop, year, season, area, production, and yield. | CSV, XLS/XLSX, JSON, XML, and REST APIs. API access requires a free registered key. | Government Open Data License – India / NDSAP. Commercial and non-commercial reuse, adaptation, and redistribution are allowed with attribution to the source department and dataset title. | Market prices update daily. Production and release datasets update periodically or annually. Exact dates vary by dataset. | High for official production and market data. Low for agronomic variety specifications. | \*\*Banana and rice:\*\* Tamil Nadu district-level production and mandi prices. Limited usefulness for botanical traits, resistance, or pedigree. |

| PPV\&FR Authority (`plantauthority.gov.in`) | Protection of Plant Varieties and Farmers’ Rights Authority, under the Ministry of Agriculture \& Farmers Welfare | Registration number, crop and variety names, registration category, applicant or breeder details, sector, certificate date, validity, and DUS morphological characters. Test guidelines include crop-specific descriptors, reference varieties, and scoring scales. | Searchable web registry, application tracking, HTML summaries, and PDFs of journals, compendia, guidelines, and notices. No public JSON or CSV API. | Registry and journal entries are public legal notices. The PPV\&FR Act, 2001 governs rights in protected varieties. Research use is permitted, with breeder authorization required for repeated use as a parental line. | Monthly journal issues through October 2026 and registrar orders in November 2026. Static pages may be older. | Very high for legal registration and standardized morphological traits. | \*\*Banana and rice:\*\* Check registration, breeder details, farmers’ varieties including Tamil Nadu landraces, and standardized DUS traits. |

| ICAR-NRCB, Tiruchirappalli (`nrcb.org.in`) | ICAR–National Research Centre for Banana | Cultivar name, genomic group, parent or selection source, duration, height, bunch weight, hands per bunch, fingers per hand, fruit length, sugar content, pest and disease response, recommended zones, spacing, and post-harvest uses. Also covers GI-tagged varieties, landraces, and biofortified varieties. | HTML cultivar profiles and photo galleries, plus PDFs of bulletins, fact sheets, reports, and extension folders in English, Tamil, and Hindi. No public API. | All rights reserved. Academic or project reference with attribution. Bulk scraping or commercial redistribution requires permission. | Footer shows 1 Dec 2026. News and events extend through late 2026. | Very high for banana in Tamil Nadu. | \*\*Banana:\*\* Primary source for cultivar traits, disease response, and Tamil-language guidance. \*\*Rice:\*\* UNKNOWN. |

| ICAR-IIRR, Hyderabad (`icar-iirr.org`) | ICAR–Indian Institute of Rice Research | Variety or hybrid name, IET or designation number, ecosystem, released states, duration, grain type, yield under normal and stress conditions, resistance genes and QTLs, and pest and disease reactions. | Filterable statewise release dashboard, structured VarietyInfo pages, and downloadable PDFs. No public REST API. | Copyrighted. Open for educational and research consultation. Commercial seed multiplication requires formal licensing or royalty agreements. | VarietyInfo last updated 19 Nov 2026. | Very high for national rice variety data. | \*\*Banana:\*\* UNKNOWN. \*\*Rice:\*\* Verify national and state releases and filter by ecosystem or stress tolerance. |

| ICAR-NRRI, Cuttack (`icar-crri.in`) | ICAR–National Rice Research Institute | Variety name, parentage or culture number, release year, ecology, duration, plant height, grain type, average yield, recommended states, and pest and disease resistance ratings. | Static HTML tables and narrative pages, plus downloadable reports and bulletins. No public API. | Publicly viewable for academic and extension reference. Breeder and TL seed procurement follows DAC/ICAR indent rules. | Site updates through 2025–2026. Popular varieties page updated July 2026. | High for breeding and ecology traits. Moderate for Tamil Nadu relevance. | \*\*Banana:\*\* UNKNOWN. \*\*Rice:\*\* Useful for pedigree and ecology, especially eastern, rainfed, and flood-prone systems. Includes some releases recommended for Tamil Nadu. |

| TNAU Agritech Portal (`agritech.tnau.ac.in`, `tnau.ac.in`) | Tamil Nadu Agricultural University | Variety name, parentage, season and sowing window, recommended districts and agro-climatic zones, duration, grain or fruit quality, average yield, spacing or seed rate, fertilizer schedule, and local pest and disease reactions. | Structured HTML crop guides, Tamil-language advisory pages, and downloadable production guides and variety compendia. No public API. | Free to read and cite for non-commercial, academic, and farmer-advisory projects with attribution to TNAU. | Variety compendia updated in 2025–2026. Individual page dates vary. | Highest for Tamil Nadu implementation. | \*\*Banana and rice:\*\* Primary source for Tamil Nadu seasons, soils, districts, and local cultivation practices. |

| KAU Agri-Infotech Portal (`kau.in`, `celkau.in`) | Kerala Agricultural University, maintained by its Directorate of Information Systems / Centre for e-Learning | Variety or clone name, release year, pedigree, breeding method, research station, land and soil ecology, cropping season, duration category, kernel color, yield, and pest, disease, and salinity tolerance. | HTML varietal tables and downloadable release booklets and practice guides. No public API. | Open for educational, research, and extension reference with attribution. Legacy pages carry a 2019 copyright notice. | Main portals updated through September 2026. Legacy static pages date to 2019. | High as a regional cross-reference. | \*\*Banana:\*\* Compare cultivars shared by Kerala and Tamil Nadu and cross-check pedigrees. \*\*Rice:\*\* Compare pedigrees and salinity-tolerant varieties for coastal conditions. |

