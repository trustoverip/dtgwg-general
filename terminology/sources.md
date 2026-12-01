# Sources and method

## Sources and versions read

| Code | Source | Version read |
|---|---|---|
| H | HTX task force: taxonomy D1 and edition 1 | D1, as at 30 Nov 2026 |
| T | [Trust Tasks specification](https://github.com/trustoverip/dtgwg-trust-tasks-spec) | WD 0.7.0, commit `26597aa` |
| C | [Credentials specification](https://github.com/trustoverip/dtgwg-cred-spec) | WD 0.7.0, commit `3fbaeb6` |
| Z | [ZKP specification](https://github.com/trustoverip/dtgwg-zkp-spec) | commit `a8ff492` (24 Nov 2026) |
| W | [First Person Project white paper](https://www.firstperson.network/white-paper) | V2.0, 3 Nov 2026 (text only; figures not read) |
| R | [RAHP toolkit](https://github.com/trustoverip/dtgwg-rahp-tf): vocabularies, lifecycle, docs and data | commit `a8f0e5a` (27 Nov 2026) |
| V | [VTI specification](https://github.com/trustoverip/dtgwg-vti-spec) | WD 0.2.0, commit `8e6b017` (30 Nov 2026) |

Also used as reference points:
- the DTG Glossary (Google Doc, last updated 24 Jan 2026);
- the [ToIP Main Glossary](https://glossary.trustoverip.org);
- the archived yoma glossary (`trustoverip/yoma`), for the governing body as a role.

## How the register was built

1. Read each source's term definitions, and how each term is used in the body text where definitions were missing or
   thin.
2. Grouped terms by concept, not by spelling. A row is a concept, for example "Delegation and authority". Its
   cells say what each source means by it.
3. Marked each row's **alignment**:
   - *Aligned*;
   - *Similar, different words*;
   - *Same word, different meaning*;
   - *One source only*.
4. Marked each row's state in the DTG Glossary:
   - *Current*;
   - *Out of date*;
   - *Missing*;
   - *Retire*.
5. Assigned each row to a **cluster** and a **priority** (P1 to P3). The reasons are in [priorities.md](priorities.md).
6. Wrote a **draft action** per row. These are suggestions to discuss, not decisions.

The requirement counts in `priorities.md` come from keyword search: lines that contain both a requirement keyword
(MUST, SHOULD, MAY and their negatives) and the term. They are a rough measure of how much testing rests on a term.

## Known limits

- HTX D1 was read as a working document, not a published specification.
- The white paper's figures were not read.
- Specifications move weekly. A row can be out of date the day after it is written, so each row should be checked
  against the current version before acting on it.
- The priority and cluster for each row are one person's first reading.
