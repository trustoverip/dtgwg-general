# DTG Terminology Alignment

> **Version:** Working paper v0.1
> **Created:** 2026-12-01
> **Editor:** [@NickyHickman](https://github.com/NickyHickman)
> **Authority:** Informative, not a DTG specification. Nothing here is agreed by any task force.
> **Source basis:** the VTI, Credentials, Trust Tasks and ZKP specifications; HTX taxonomy D1; the RAHP toolkit;
> the First Person Project white paper V2.0; the DTG Glossary; the ToIP Main Glossary. Versions are in [sources.md](sources.md).
> **Source state:** Sources as they stood on 2026-12-01. Later changes are not reflected unless this folder is updated.
> **AI assistance:** The register and first drafts were prepared with an AI assistant (Claude) and reviewed and edited by the editor.

The DTG specifications, task forces and the white paper use the same words with different meanings. This folder puts
them side by side, so that the working group can decide which meaning to keep, who owns each term, and where it lives.

Discussion: [dtgwg-general #37](https://github.com/trustoverip/dtgwg-general/discussions/37).

## What is here

| File | What it holds |
|---|---|
| [register.csv](register.csv) | 71 terms. One row per term, one column per source, with a priority, a cluster and a draft action. GitHub shows it as a searchable table; it also opens in Excel or Google Sheets |
| [priorities.md](priorities.md) | Why divergence matters now, and which groups of terms to tackle first |
| [proposal.md](proposal.md) | A proposal for doing it in GitHub with Spec-Up-T: one home per term, and how people can contribute with or without GitHub |
| [sources.md](sources.md) | What was read, which version, and how the register was built |
| [alignment-map.html](https://trustoverip.github.io/dtgwg-general/terminology/alignment-map.html) | The visual map: layers, common ground, and the term-by-term crosswalk (select a term to see each source's meaning) |
| [slides-2026-12-02.html](https://trustoverip.github.io/dtgwg-general/terminology/slides-2026-12-02.html) | The slides from the DTGWG session of 2 December 2026 |

## The short version

- **33 of the 71 terms** are the same word with different meanings in different sources.
- **The VTI specification**, the umbrella spec, links only the ToIP Main Glossary. It does not use the credential names
  or "correlation scope", and it reuses the retired "persona DID" and "relationship DID" names for its DID classes.
- **First priorities:**
  - the entity model (entity, party, actor, thing, role), which everything else rests on;
  - acting for others: delegation, authority, principal, guardian;
  - joining, membership and vouching;
  - the seams between specifications: flow, ceremony, outcome, binding;
  - assurance and risk vocabulary;
  - registries.
- **The proposal:** a `dtgwg-glossary` Spec-Up-T repository in which each term has one owner, and every specification
  links to the owner's definition instead of writing its own.

## Starting points for the entity model, the first priority (open for discussion)

These come from the ToIP Main Glossary and eSSIF-Lab, with DTG notes:

- An **entity** has three branches: **party**, **actor** and **thing**. A thing can be man-made or natural.
- The **governing body** is a role held by a party or set of parties, not a party in its own right.
- A **VTC** is an organisation in the ToIP sense. It may be socially mandated rather than legally constituted. Legal
  standing is an attribute it may assert. Who may assert it depends on their relationship with the VTC.
- A **natural thing** (a river, a forest) can be a party where it is recognised, legally or socially, and it acts
  through agents. The ToIP Main Glossary currently says both that a thing "cannot be a party" and that recognised natural
  things "can be parties". That needs raising with the ToIP Concepts and Terminology WG.

## How to comment

- On the approach, and on anything you think is missing: the Discussion linked above.
- On a single term: open an issue or comment on the Discussion, quoting the register ID (for example `TA-007` for
  Registry).
- To change the register: a pull request to `register.csv`. Please don't renumber the IDs; add new rows at the end.
