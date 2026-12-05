# TSP-17 · Tattvasaṅgrahapañjikā chapter 17 (*pratyakṣalakṣaṇaparīkṣā*)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24862639.svg)](https://doi.org/10.5281/zenodo.24862639)

A TEI/XML encoding of the 17th chapter of Kamalaśīla's *Tattvasaṅgrahapañjikā*
(kārikās 1212–1360). The encoding annotates the chapter's debate structure
(*vāda* sections with *pūrvapakṣa*/*uttarapakṣa* divisions), text reuse,
and referring strings for persons, schools, and works. This release contains
the data file and its schema.

**Author**: Yulhui Cho · yulhuicho@gmail.com
**Version**: 2.1.0 · **Released**: 2026-12-05
**License**: [CC BY 4.0](LICENSE)

---

## Repository layout

```
.
├── data/
│   └── TSP-17-tei-v2.1.0.xml       TEI-encoded text (kārikās 1212–1360)
├── schema/
│   ├── TSP-17-schema.odd           TEI ODD schema (source; defines encoding conventions)
│   └── TSP-17-schema.rng           RELAX NG + Schematron generated from the ODD (for validation)
├── CITATION.cff                     Citation metadata (GitHub-recognized)
├── RELEASE_NOTES.md                 Changes since v2.0.0
├── LICENSE                          License text
└── README.md                        This file
```

---

## Text and encoding

- **Text**: *Tattvasaṅgrahapañjikā* chapter 17 (*pratyakṣalakṣaṇaparīkṣā*)
- **Author**: Kamalaśīla (8th c. CE)
- **Base text**: Reconstituted from published editions
  (Shastri 1968 · Krishnamacharya 1926), with editorial variants between
  these editions recorded in `<app>` elements
- **Note on manuscript readings**: This encoding is *not* a full
  collation of the Sanskrit manuscript tradition. Manuscript readings
  from the Jaisalmer (`#Jms`) and Pāṭaṇ (`#Pams`) codices are included
  only in exceptional cases — for instance, where a manuscript reading
  is adopted in the `<lem>` (e.g., `eva sa bruvan` at TS1235) or where a
  marginal note provides a scholarly identification of a pronominal
  referent (e.g., `sa = sumatiḥ` at TSP1266, `tad = kumārilaḥ` at
  TSP1296).
- **Encoding**: TEI P5 (Text Encoding Initiative), UTF-8
- **Scope**: 149 kārikās (1212–1360)
- **Schema**: Project-specific ODD in `schema/TSP-17-schema.odd`, extending
  TEI P5 with the semantic attributes, value lists and Schematron constraints
  used in this edition. `schema/TSP-17-schema.rng` is the RELAX NG schema
  (with embedded Schematron rules) generated from the ODD; the data file is
  associated with it through `xml-model` processing instructions and
  validates against it

### Semantic annotations

| element | purpose | count |
|---|---|---|
| `<div type="topic">` | four philosophical topics | 4 |
| `<div type="vāda">` | debate section grouped by opponent | 9 |
| `<div type="pūrvapakṣa">` | opponent's position | 12 |
| `<div type="uttarapakṣa">` | Śāntarakṣita's reply verses | 12 |
| `<q>` | text reuse (quotation 37, report 6, reuse 25, adaptation 3, internal 3) | 74 |
| `<seg type="attribution">` | attribution unit: source (`<rs>`) + introducing verb + content (`<q>`) | 35 |
| `<rs>` | referring string for persons, groups, works, and pronominal substitutes | 122 |
| `<person>` | historical scholar registered in header | 17 |
| `<org>` | philosophical school/tradition | 12 |
| `<bibl>` | source text or manuscript witness registered in header | 16 primary + 2 secondary |
| `<relation>` | commentary / membership / alias relations | 16 |
| `<app>` | text-critical apparatus with `<lem>` and `<rdg>` variants | 64 |

### Attribute conventions

- `@type` on `<q>`: `quotation` / `emendation` / `report` / `reuse` /
  `adaptation` / `internal`, following the classification in Ham 2026
  (explicit reference with *iti*: `quotation` = verbatim, `emendation` =
  wording adjusted, `report` = thought conveyed in the author's words;
  silent reference: `reuse`, `adaptation`; self-reference: `internal`).
  `adaptation` is also used where an argument is recast without shared wording.
  `emendation` does not occur in this chapter. Quotations that stand outside
  an attribution unit (7) are whole verses of the Tattvasaṅgraha that reproduce
  an opponent's verse; their attribution is made in the surrounding commentary
- `@ana` on `<q>` and `<rs>`: `authoritative` / `neutral` / `critical` / `affirmative`
- `@cert` on `<rs>` and `<q>`: `high` / `medium` / `low` / `unknown`
  (TEI standard `teidata.certainty`; project convention: `medium` for
  generalizing suffixes such as `-ādi`; `low` for identifications based
  on marginal evidence or contextual inference alone)
- `@source` on `<q>` and `<lem>`/`<rdg>`: `#<bibl-id>` (possibly multiple,
  space-separated)
- Sentinel value `unknown` on `@source`, `@who` and `@key`: unidentified
  source, speaker or referent (project convention — a literal string, not a
  pointer; allowed by the project ODD, but generic TEI schemas will flag it)
- `@who` on `<q>`: `#<person-id>` or `#<org-id>` (the speaker; supports
  multi-token). Required when `source="unknown"`
- `@who` on `<div type="vāda|pūrvapakṣa|uttarapakṣa">`: holder of the position
- `@ref` on `<rs>`: `#<id>` of a person, school or work in the header
  (possibly multiple, space-separated); `@key` survives only as
  `key="unknown"`
- `@type` on `<rs>`: `person` / `group` / `text` (the schema also provides
  `view`, used in other chapters of the project)
- `@n` on `<q>`: locus within source (`SRC:LOCUS` prefix for multi-source)
- `@resp` on `<rs>`: attribution of identification to a witness or scholar
  (e.g., `resp="#Jms #Pams"` for identifications supported by marginal notes
  in the Jaisalmer and Pāṭaṇ manuscripts)

---

## Citation

If you use this data, please cite as:

> Cho, Yulhui. (2026). *Tattvasaṅgrahapañjikā chapter 17
> (pratyakṣalakṣaṇaparīkṣā): TEI-Encoded Reference Dataset*
> (Version 2.1.0) [Dataset]. Zenodo.
> https://doi.org/10.5281/zenodo.24862639

A machine-readable [`CITATION.cff`](CITATION.cff) is included for automatic
citation-metadata extraction (BibTeX, APA, RIS, etc.).

---

## License

- **Data and schema** (`data/`, `schema/`):
  licensed under the Creative Commons Attribution 4.0 International License
  ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). The ODD file
  incorporates material from the TEI P5 Guidelines, which are dually licensed
  under CC BY and BSD-2-Clause by the TEI Consortium.
See [`LICENSE`](LICENSE) for the full text. Figures and code are not part of this
release.

Attribution requires citing the author, project title, version, and a link
to this repository.

---

## Acknowledgments

- TEI Consortium for the P5 guidelines
- Classification of text reuse (`<q @type>`) and the attribution model:
  Ham, Hyoung Seok. 2026. "TEI for Mapping Intellectual Networks of a Sanskrit
  Śāstra: An Interim Report on the Tattvasaṅgrahapañjikā Encoding Project."
  *Korean Journal of Buddhist Studies* 88: 265–286.
  https://doi.org/10.21482/jbs.88..202609.265
- Editorial base texts:
  - Shastri, D. (ed.). 1968. *Tattvasaṅgraha of Ācārya Shāntarakṣita with the
    Commentary 'Pañjikā' of Shrī Kamalashīla* (Bauddha Bharati Series).
  - Krishnamacharya, E. (ed.). 1926. *Tattvasaṅgraha of Śāntarakṣita with the
    Commentary of Kamalaśīla* (Gaekwad's Oriental Series).

---

## Contact

For questions, corrections, or contributions:
- Open a GitHub issue on this repository, or
- Contact **Yulhui Cho** — <yulhuicho@gmail.com>
