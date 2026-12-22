# MCCSys Authors Atlas

**Open the atlas: https://atlas-science.github.io/MCCSys_atlas/**

A map of the people of **MCCSys, the Workshop on Memory-Centric Computing Systems**: a workshop on computers that calculate right inside the memory, where the data already are, instead of carrying the data to the processor and back.

- Every circle is a person who wrote a paper or gave a talk at MCCSys.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's MCCSys papers and co-authors.
Type a name or a word of a title in the search box.

## A workshop with several hosts

MCCSys has its own organizers and programme committee, but it met together with bigger conferences
(its *hosts*). It began in March 2025 with ASPLOS in Rotterdam and meets several times a year, each time with another big conference: ASPLOS, ICS, ISCA and HPCA.

| Host | Conference | Years |
|---|---|---|
| ICS | ACM International Conference on Supercomputing | 2025-2026 |
| ASPLOS | ACM International Conference on Architectural Support for Programming Languages and Operating Systems | 2025-2026 |
| ISCA | International Symposium on Computer Architecture | 2025-2026 |
| HPCA | IEEE International Symposium on High-Performance Computer Architecture | 2026 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the MCCSys galaxy
lies partly inside the galaxy of ICS, as much as its share of the editions held there.

## What is inside

The papers and talks of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the
current build are in [`data/stats.json`](data/stats.json).

- **Papers** come from dblp, which gives every author an id of their own: the workshop's
  part of a book shared with other workshops (found by the pages of the book's table of contents).
- **Talks** (keynotes, tutorials, panels) and some papers come from the programme pages of
  the workshop and of its host. They are shown with a label and counted apart from the papers.
- **Not complete yet**: the co-authors of the talks (the programmes name only the speaker).

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: edition, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each edition, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
