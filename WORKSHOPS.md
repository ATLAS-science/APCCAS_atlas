# Events held together with APCCAS

These meetings were held together with APCCAS and have organizers of their own, so each has an atlas of its own.
Their papers and talks are not counted as APCCAS works.

| Event | Full name | With APCCAS | Where it is |
|---|---|---|---|
| [Memory-Centric Design](https://atlas-science.github.io/APCCAS_atlas/memcentric/) | Workshop on Memory-Centric Design for Next-Generation AI Systems | 2026 | folder `memcentric/` here |
| [PrimeAsia](https://atlas-science.github.io/PrimeAsia_atlas/) | IEEE Asia Pacific Conference on Postgraduate Research in Microelectronics and Electronics | 2018, 2019, 2021, 2022, 2023 | [PrimeAsia_atlas](https://github.com/ATLAS-science/PrimeAsia_atlas): alone in 2009-2013, 2015, 2017 |

In 2024 PrimeAsia was one session of APCCAS, so its papers of that year are in the APCCAS atlas.
The satellite workshop RF Frontiers of 2026 and the GeronCAS workshop of 2021 name no organizers of their own; they are
sessions of APCCAS here.

The data of a workshop are two tables, `<workshop>/data/sources/editions.tsv` and `items.tsv`. To rebuild one:
`ATLAS_SUB=memcentric python3 tools/import_items.py`, then `sh tools/build_workshops.sh`.
