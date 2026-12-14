# Awesome Carbon Credit Data [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open data on carbon credits: official registry exports, research databases, parsers and tools for voluntary carbon market data.

Carbon credit data is scattered across a dozen registries, each with its own export format, serial number scheme and terms of use. This list collects the primary sources first, then the projects that clean, join or explain them. Every entry links to the publisher's own page. Check each source's terms of use before redistributing its data.

## Contents

- [Official registries](#official-registries)
- [Compliance and UN mechanisms](#compliance-and-un-mechanisms)
- [Research databases](#research-databases)
- [Integrity and labels](#integrity-and-labels)
- [Parsers and code](#parsers-and-code)
- [Lookup and exploration tools](#lookup-and-exploration-tools)
- [Related lists](#related-lists)

## Official registries

- [Verra Registry](https://registry.verra.org/) - Projects, issuances and retirements for the Verified Carbon Standard (VCS); search results export to CSV.
- [Gold Standard Impact Registry](https://registry.goldstandard.org/) - Projects, credits and retirements under Gold Standard for the Global Goals.
- [Climate Action Reserve](https://www.climateactionreserve.org/) - North American offset registry; public reports through [the Reserve registry](https://thereserve2.apx.com/).
- [ACR](https://acrcarbon.org/) - American Carbon Registry programme; public project and credit reports from its registry.
- [ART TREES](https://www.artredd.org/) - Architecture for REDD+ Transactions, jurisdictional forest credits.
- [Global Carbon Council](https://globalcarboncouncil.com/) - Programme and registry based in the Gulf region.
- [Cercarbono](https://registry.cercarbono.com/) - Registry used widely in Latin America.
- [Puro.earth Registry](https://registry.puro.earth/) - Carbon removal certificates (CORCs) for biochar, wood products and other durable removals.
- [Isometric Registry](https://registry.isometric.com/) - Carbon removal credits with public verification documents.

## Compliance and UN mechanisms

- [CDM project search](https://cdm.unfccc.int/Projects/projsearch.html) - The UNFCCC Clean Development Mechanism project database, the origin of many credits now moving to Article 6.4.

## Research databases

- [Berkeley Voluntary Registry Offsets Database](https://gspp.berkeley.edu/research-and-impact/centers/cepp/projects/berkeley-carbon-trading-project/offsets-database) - Berkeley Carbon Trading Project's spreadsheet joining projects, issuances and retirements across the major voluntary registries, updated regularly.
- [CarbonPlan OffsetsDB](https://carbonplan.org/research/offsets-db) - Harmonized project and credit records from several registries, with a public explorer; code in [offsets-db-data](https://github.com/carbonplan/offsets-db-data).
- [Climate Action Data Trust](https://climateactiondata.org/) - Metadata layer linking records across registries to reduce double counting.
- [carbon-registry-open-data](https://github.com/offsetmap/carbon-registry-open-data) - Aggregate tables (by registry, country and year) derived from public registry records, with as-of dates.

## Integrity and labels

- [ICVCM](https://icvcm.org/) - Integrity Council for the Voluntary Carbon Market; Core Carbon Principles and the list of approved methodologies.

## Parsers and code

- [carbon-registry-skill](https://github.com/offsetmap/carbon-registry-skill) - Claude Code skill and plugin marketplace that answers issuance, retirement and project-count questions from the CC BY tables, with sources.
- [carbon-credit-serial-parser](https://github.com/offsetmap/carbon-credit-serial-parser) - MIT-licensed parser for Verra and Gold Standard serial numbers (vintage, project ID, block range).
- [offsets-db-data](https://github.com/carbonplan/offsets-db-data) - Python package that downloads and cleans registry exports for OffsetsDB.
- [offsetmap-snippets](https://github.com/offsetmap/offsetmap-snippets) - Bookmarklet and Google Sheets snippets for looking up a project from its registry ID.

## Lookup and exploration tools

- [OffsetMap project lookup](https://offsetmap.com/project-lookup) - Look up a project or serial number across registries.
- [The Ledger](https://offsetmap.com/blog/) - Dated, sourced articles and tables on issuances and retirements by country and project type.
- [CarbonPlan OffsetsDB explorer](https://carbonplan.org/research/offsets-db) - Browse harmonized projects and credits.

## Related lists

- [awesome-sustainable-finance](https://github.com/open-risk/awesome-sustainable-finance) - Open source tools and data for sustainable finance.
- [co3org](https://github.com/co3org) - Repositories on open climate and carbon data.

## Contributing

Contributions welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.

Disclosure: this list is maintained by OffsetMap, and entries marked with an offsetmap.com or github.com/offsetmap link are ours. Inclusion of any other source does not imply endorsement either way.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/) The list itself (not the linked data) is released under CC0.
