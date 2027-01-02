# v2.2.1 — 2027-01-02

Completion of the attitude annotation in the TEI/XML edition of *Tattvasaṅgrahapañjikā*
chapter 17. The Sanskrit text, the pointers and the schema are unchanged from v2.2.0.

## Data (`data/TSP-17-tei-v2.2.1.xml`)

- **Attitude**: `@ana` supplied on the 15 `<rs>` and 2 `<q>` that lacked it; every `<rs>` (122)
  and `<q>` (74) in the body now carries one.
  - `critical` (10): *parair* TS 1212 (Vaiśeṣika); *bhavatāṃ* ad TS 1269 (Bauddha, within Sumati's
    pūrvapakṣa); *parair* TS 1294 and its pratīka (Mīmāṃsā); *bhāviviktādayo* ad TS 1306;
    *eke* TS 1312 and *eka* in its pratīka (Bauddha); the quotation *yadi pramāṇaphalayor bhedo …*
    ad TS 1344; *kaumārilam* ad TS 1349–1350; *ye* ad TS 1358–1360 (Bauddha).
  - `authoritative` (3): the reuse of PV 3.294a in TS 1312; *ācāryasya* ad TS 1323 (Dignāga);
    the internal reference *sarvajñasiddhau* ad TS 1341–1342.
  - `affirmative` (2): *bauddhasya* ad TS 1270; *asmābhis* ad TS 1331–1338.
  - `neutral` (2): *bhavatām* ad TS 1298–1299 and *bhavatāṃ* ad TS 1314–1319, where an opponent
    appeals to what the Buddhist addressee himself accepts.
- **Attitude revised**: the quotation of VP 3.1.12 ad TS 1225 (*jātau padārthe …*) changed from
  `authoritative` to `affirmative`, in line with the other two Bhartṛhari quotations; *sa* (Sumati)
  ad TS 1264–1266 changed from `neutral` to `critical`, in line with *tasya* in the same passage.
- Totals: `<rs>` critical 65, authoritative 25, affirmative 22, neutral 10; `<q>` authoritative 39,
  critical 28, affirmative 4, neutral 3.
- `<edition>` and `<revisionDesc>` updated.

# v2.2.0 — 2026-12-08

Correction to the header of the TEI/XML edition of *Tattvasaṅgrahapañjikā* chapter 17.
The Sanskrit text, the annotations and the schema are unchanged from v2.1.0.

## Data (`data/TSP-17-tei-v2.2.0.xml`)

- **Header**: the notes on the persons Uddyotakara and Bharga located the phrase
  *bhargabhāradvājaprabhṛtayaḥ* in TSP1237; it stands in the commentary ad TS 1238–1241
  (`<div xml:id="TSP1238_1239_1240_1241">`). Both notes now read TSP1238ff.
- `<edition>` and `<revisionDesc>` updated.

# v2.1.0 — 2026-12-05

Second public release of the TEI/XML edition of *Tattvasaṅgrahapañjikā* chapter 17.
It consolidates every revision made since v2.0.0 (2026-07-12). The Sanskrit text is
unchanged except for the four small corrections listed under "Text" below.

## Data (`data/TSP-17-tei-v2.1.0.xml`)

- **Pointers**: `<rs>`, `<author>` and `<affiliation>` now identify their target with
  `@ref="#id"` instead of `@key` (116 + 12 + 17 attributes). `@key` survives only as
  `key="unknown"` (6). The by-name value *Nyāyamukha* points to the bibl id `NMukh`.
- **Debate structure**: `<div type="vāda|pūrvapakṣa|uttarapakṣa">` names the holder of
  the position with `@who` instead of `@ana` (33 divisions).
- **Attribution**: every `<seg>` carries `type="attribution"` (35; one attribution unit added ad TS 1348).
- **Text reuse**: the `<q @type>` value `reference` is retired. Its 33 instances are now
  `report` (6, explicit, inside an attribution unit), `reuse` (24, silent; among them
  the outer `<q>` of TS 1213, now identified with NB 1.4 as well as PVin 1.4'bc'),
  `adaptation` (2: ad TS 1246 and TS 1331–1336, where an argument of the Pramāṇavārttika is
  recast without shared wording) and `internal` (1: *aśakyasamayatvādiḥ* ad TS 1329, which
  points to TS 1263),
  following the classification in Ham 2026. The two former `emendation` values, both
  silent, become `adaptation` (TS 1263 < PV 3.249) and `reuse` (its commentary < PVP);
  the latter `<q>` now ends before the verse number.
- **Identifications corrected**: *svayūthyāḥ* ad TS 1323 is the group Bauddha (was the
  person Dignāga); the speaker of the quotation ad TS 1344 is Bauddha (was Kumārila);
  the report ad TS 1358–1360 receives `who="#Bauddha"`.
- **Internal reference**: TS 3 is cited as `source="#TS" n="3"`.
- **Loci**: ŚV pratyakṣa 254 (was 258) ad TS 1291; *nāmajātyādiyojanā* ad TS 1224 assigned to
  PS (was PSV); PSV loci given by kārikā number instead of page and line; stray full stops,
  spaces and a curly apostrophe removed from `@n`.
- **Header**: encoder declared in `<respStmt>`; `<revisionDesc>` added; the four
  `<listRelation>` blocks moved from `<particDesc>` into `<listPerson>` (TEI does not allow
  them as direct children of `<particDesc>`); schema declared by `xml-model` pointing to the
  RELAX NG file.
- **Text**: reading *paritādirūpeṇa* ad TS 1332; segmentation ad p. 398; *spaṣṭārtha-* for
  *sparṣṭārtha-* ad TS 1331–1338; sandhi resolved at
  the boundary of one pratīka (*paricchedaphalatva ityādinā* ad TS 1348).

Counts are otherwise unchanged: 74 `<q>`, 122 `<rs>`, 64 `<app>`, 17 persons,
12 schools, 16 + 2 bibliographic records.

## Schema (`schema/TSP-17-schema.odd`)

- `<rs @type>` gains the value `view`; `<rs @ref>` and `<q @who>` accept several pointers.
- `<q @type>` is a closed list of six values.
- `<q>` with `source="unknown"` must carry `@who` (a pointer, or `who="unknown"`).
- `schema/TSP-17-schema.rng` (RELAX NG with embedded Schematron), generated from the ODD,
  replaces the DTD of v2.0.0. The data file validates against it.
- Corrections to the ODD found on compilation: duplicate declarations of `@who` on `<q>` and
  of `@ana`/`@resp` on `<rs>` removed; an old customisation of `att.datable.w3c` dropped, so
  that `@notBefore`/`@notAfter` on `<floruit>` are allowed again.

## Figures and code

- Not included in this release. v2.0.0 shipped four figures with notebooks and build scripts;
  v2.1.0 contains the data file and the schema only.

## License

CC BY 4.0 (data, schema)
