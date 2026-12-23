# APCCAS Authors Atlas

**Open the atlas: https://atlas-science.github.io/APCCAS_atlas/**

A map of the people of **APCCAS, the IEEE Asia Pacific Conference on Circuits and Systems**. A *circuit* is a set of
electronic parts joined together to do one job; a *system* is many circuits working as a whole. A simple example is a
hearing aid: one circuit amplifies the sound, another turns it into numbers, a third removes the noise.
APCCAS is the regional sister of [ISCAS](https://atlas-science.github.io/ISCAS_atlas/), the world symposium on
circuits and systems.

- Every circle is a person who took part in APCCAS.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's APCCAS papers and co-authors.
Type a name or a word of a title in the search box.

## What is inside

The meetings of 1992-2026: every two years until 2018, every year since then. The exact numbers of the current build are
in [`data/stats.json`](data/stats.json).

- **Papers** of 1994-2026. A paper presented in a poster session is a paper here, because it is reviewed and printed
  like the others.
- **Live demonstrations** of 2014, 2016, 2024 and 2026.
- **Programmes**: the sessions with the papers in them for 2008, 2012, 2014, 2018, 2021-2024 and 2026; the session chairs of
  2008, 2012, 2021, 2024 and 2026; keynotes of 2008, 2020-2022, 2024 and 2026; tutorials of 2021 and 2026.
- **Events held together with APCCAS** that have organizers of their own are atlases of their own:
  see [WORKSHOPS.md](WORKSHOPS.md).

## Where the data come from

- [dblp](https://dblp.org/db/conf/apccas/), the computer science bibliography (dump of 2026-12-23, licence CC0), for 2002,
  2006-2025. dblp gives every author an id of their own, so two people with the same name stay two circles.
- [Crossref](https://www.crossref.org/), where IEEE registers its papers, for the years that dblp lacks: 1994, 1996, 1998,
  2000, 2004 and 2026, and for two single papers of 2006 and 2016 (`data/sources/extra-apccas.tsv`). These authors were
  matched with dblp when only one person fits. In the old records many names have initials only ("K. Fujita"); such a
  person may stand on the map twice, once with the initials and once with the full name.
- Every year was compared with Crossref on 2026-12-23.
- The programmes: the contents pages of the printed proceedings, the programme book of 2021 and the pages of the
  conference. Each file in `data/programs/` names its source.

## What is missing

- The papers of 1992 (Sydney).
- The sessions of 1994-2006, 2010, 2016, 2019, 2020 and 2025.
- The session chairs of these years and of 2014, 2018, 2022 and 2023.
- The keynotes of the other years; the titles of the keynotes of 2024.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/APCCAS_atlas/issues).
